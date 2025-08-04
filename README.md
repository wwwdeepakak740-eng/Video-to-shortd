import streamlit as st
import pytube
from moviepy.editor import VideoFileClip, concatenate_videoclips
from pydub import AudioSegment
import numpy as np
import os
from pathlib import Path

# Function to download YouTube video
def download_youtube_video(url, output_path):
    try:
        yt = pytube.YouTube(url)
        stream = yt.streams.filter(progressive=True, file_extension='mp4').first()
        stream.download(output_path=output_path, filename='input_video.mp4')
        return os.path.join(output_path, 'input_video.mp4')
    except Exception as e:
        st.error(f"Error downloading video: {e}")
        return None

# Function to detect highlights based on audio peaks
def detect_highlights(audio_path, duration=15, num_clips=3):
    audio = AudioSegment.from_file(audio_path)
    samples = np.array(audio.get_array_of_samples())
    threshold = np.percentile(np.abs(samples), 90)  # Top 10% loudness
    chunks = []
    chunk_duration = duration * 1000  # Convert to milliseconds
    for i in range(0, len(audio) - chunk_duration, 1000):
        chunk = audio[i:i + chunk_duration]
        if chunk.max_dBFS > threshold:
            chunks.append((i / 1000, (i + chunk_duration) / 1000))
        if len(chunks) >= num_clips:
            break
    return chunks

# Function to create short clips
def create_short_clips(video_path, highlight_times, output_dir):
    video = VideoFileClip(video_path)
    clips = []
    for i, (start, end) in enumerate(highlight_times):
        if end <= video.duration:
            clip = video.subclip(start, end)
            output_path = os.path.join(output_dir, f"short_clip_{i+1}.mp4")
            clip.write_videofile(output_path, codec="libx264", audio_codec="aac")
            clips.append(output_path)
    video.close()
    return clips

# Streamlit app
st.title("AI Video to Shorts Converter")
st.write("Paste a YouTube URL or upload a video to convert it into short clips.")

# Input options
input_option = st.radio("Choose input method:", ("YouTube URL", "Upload Video"))
video_path = None
output_dir = "output_clips"
os.makedirs(output_dir, exist_ok=True)

if input_option == "YouTube URL":
    url = st.text_input("Enter YouTube URL:")
    if st.button("Process URL"):
        if url:
            with st.spinner("Downloading video..."):
                video_path = download_youtube_video(url, "temp")
        else:
            st.error("Please enter a valid URL.")
else:
    uploaded_file = st.file_uploader("Upload a video file", type=["mp4", "avi", "mov"])
    if uploaded_file and st.button("Process File"):
        video_path = os.path.join("temp", "input_video.mp4")
        os.makedirs("temp", exist_ok=True)
        with open(video_path, "wb") as f:
            f.write(uploaded_file.getbuffer())

# Process video
if video_path and st.button("Generate Shorts"):
    with st.spinner("Analyzing video..."):
        # Extract audio for highlight detection
        video = VideoFileClip(video_path)
        audio_path = os.path.join("temp", "temp_audio.wav")
        video.audio.write_audiofile(audio_path)
        video.close()

        # Detect highlights
        highlights = detect_highlights(audio_path, duration=15, num_clips=3)

        # Create short clips
        if highlights:
            with st.spinner("Creating short clips..."):
                clips = create_short_clips(video_path, highlights, output_dir)
                st.success("Clips generated successfully!")
                for i, clip_path in enumerate(clips):
                    st.video(clip_path)
                    with open(clip_path, "rb") as file:
                        st.download_button(
                            label=f"Download Clip {i+1}",
                            data=file,
                            file_name=f"short_clip_{i+1}.mp4",
                            mime="video/mp4"
                        )
        else:
            st.error("No highlights detected. Try a different video.")

# Clean up
if video_path:
    if os.path.exists(video_path):
        os.remove(video_path)
    if os.path.exists(os.path.join("temp", "temp_audio.wav")):
        os.remove(os.path.join("temp", "temp_audio.wav"))
