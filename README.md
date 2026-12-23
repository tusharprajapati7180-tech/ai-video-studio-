# Setup
1. Put `index.html` in your GitHub Pages repository.
2. Deploy `backend/` as a Docker service with HTTPS, always on (2+ GB RAM, 5+ GB disk).
3. Set these variables on the server only:
   - `APP_TOKEN`: a long password you choose
   - `ALLOWED_ORIGIN`: e.g. `https://yourname.github.io` (no path, no final slash)
   - `ANTHROPIC_API_KEY`: for story analysis
   - `VIDEO_API_URL`, `VIDEO_API_KEY`: your video service or adapter
4. `VIDEO_API_URL` receives `{mode,prompt,image,aspect_ratio,duration:8}` and returns
   `{"video_url"}` or `{"status_url"}` (then `{"status","video_url","error"}`).
   Most providers use a different format, so you need a small adapter.

# Limits
Single user. Jobs are held in memory and lost on restart. Uploads are not resumable.
A failed job restarts from the beginning and may be billed again.
Files are deleted when a job finishes or fails; old jobs and videos are removed when a new job starts after 24 h.
Hindi voices use `edge-tts`, an unofficial free service; use a paid TTS for commercial work.
