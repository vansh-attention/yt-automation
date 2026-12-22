# YT Automation

Automated YouTube content workspace for planning, producing, packaging, and publishing **Long-Form** videos and **Shorts**.

> **Status:** Initial repository setup — the folder structure is ready, and automation scripts, dependencies, and upload workflows have not been added yet.

## Overview

This repository organizes YouTube automation workflows into two separate content tracks:

- **`LongForm/`** — Full-length horizontal videos (`16:9`) including scripts, visual/audio assets, thumbnails, metadata, and editing/rendering workflows.
- **`Shorts/`** — Vertical short-form videos (`9:16`) built for faster scripting, rendering, captioning, and publishing cadence.

## Planned Pipeline

Once automation tooling is added, each track is intended to cover:

1. **Topic & Script** — Research, hooks, outlines, and finalized scripts.
2. **Voiceover & Audio** — Narration, music, and sound effects.
3. **Visuals & Editing** — Clips, graphics, captions/subtitles, and rendering.
4. **Packaging** — Titles, descriptions, tags, chapters, and thumbnails.
5. **Upload & Scheduling** — Authenticated uploads (starting as `private`/`unlisted` for review) via the YouTube Data API v3.
6. **Review & Iteration** — Tracking upload status and refining prompts/templates.

## Repository Structure

```text
YT-Automation/
├── LongForm/      # Long-form YouTube video workflows and assets (16:9)
├── Shorts/        # YouTube Shorts workflows and assets (9:16)
└── README.md      # Project overview and setup guide
```

> **Note:** Git does not track empty directories. Add a `.gitkeep` file or workflow files inside `LongForm/` and `Shorts/` if you want them present in the remote repository.

## Setup

### 1. Prerequisites

**Required now:**
- [Git](https://git-scm.com/)
- GitHub account with access to https://github.com/vansh-attention/yt-automation

**Recommended once automation scripts are added** *(no stack is locked in yet)*:
- **Runtime:** Python 3.11+ or Node.js 20+ (depending on the tooling you choose)
- **Media tooling:** [FFmpeg](https://ffmpeg.org/) for video/audio processing and rendering
- **Google Cloud project:** For programmatic uploads via the YouTube Data API v3

### 2. Clone the Repository

```bash
git clone https://github.com/vansh-attention/yt-automation.git
cd yt-automation
```

If you are connecting an existing local folder instead:

```bash
git init -b main
git remote add origin https://github.com/vansh-attention/yt-automation.git
```

### 3. Check Git Configuration

Verify your remote and commit author details before pushing:

```bash
git remote -v
git config user.name "<your-name>"
git config user.email "<your-email>"
```

### 4. YouTube API & Environment Setup *(for upload automation)*

When adding automated YouTube uploads:

1. Open the [Google Cloud Console](https://console.cloud.google.com/) and create or select a project.
2. Enable **YouTube Data API v3** under **APIs & Services → Library**.
3. Configure the **OAuth consent screen** (add your Google account as a test user while in testing mode).
4. Create an **OAuth 2.0 Client ID** (application type: **Desktop app**) and download the JSON file locally (for example, `secrets/client_secret.json`).
5. Create a local `.env` file using placeholder paths like:

```env
YOUTUBE_CLIENT_SECRETS_PATH=secrets/client_secret.json
YOUTUBE_TOKEN_PATH=secrets/token.json
YOUTUBE_DEFAULT_PRIVACY=private
```

### 5. Recommended `.gitignore` Entries

Before committing generated outputs or local secrets, add a `.gitignore` covering:

- OS files (`.DS_Store`)
- Environment files and credentials (`.env`, `secrets/`, `client_secret*.json`, `token*.json`)
- Dependencies and build/cache folders (`node_modules/`, `.venv/`, `__pycache__/`)
- Large rendered media and temp files (`*.mp4`, `*.mov`, `*.wav`, `*.mp3`, `output/`, `tmp/`) unless you intentionally use Git LFS

## Content Tracks

| Track | Folder | Format | Typical Workflow Focus |
| --- | --- | --- | --- |
| Long-Form | `LongForm/` | `16:9` horizontal | Deep-dive scripts, chapters, thumbnails, longer renders |
| Shorts | `Shorts/` | `9:16` vertical | Tight hooks, captions, fast batch generation |

## Next Steps

- [ ] Choose the automation stack (Python / Node.js / Remotion / FFmpeg / etc.)
- [ ] Add a `.gitignore` (and `.gitkeep` files inside `LongForm/` and `Shorts/`)
- [ ] Add `LongForm/` and `Shorts/` pipeline scripts and templates
- [ ] Configure YouTube Data API v3 OAuth upload workflow
- [ ] Make and push the initial commit to `main`

## Security

Never commit API keys, `.env` files, OAuth `client_secret*.json` files, or saved OAuth tokens to this repository. Keep default automated uploads set to `private` until metadata and renders are verified.
