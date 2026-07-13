# AGENTS.md

## Cursor Cloud specific instructions

### What this project is
Single Python app: the **Reddit Video Maker Bot**. Two interfaces over one pipeline:
- **CLI** (`main.py`) — the core product; generates a Reddit read-aloud MP4 into `results/`.
- **Flask GUI** (`GUI.py`) — optional management UI on `http://localhost:4000` to browse generated videos, manage background assets, and edit `config.toml`.

There is **no automated test suite** (CI only runs Black + isort). Setup commands are documented in `README.md`; lint config lives in `.github/workflows/lint.yml` / `fmt.yml`.

### Environment already provided by the update script
The update script creates a `venv/` and installs `requirements.txt` plus `black`+`isort` (the CI lint tools, which are not in `requirements.txt`). Always run Python via `./venv/bin/python`. Playwright's Chromium and its system libraries are baked into the VM snapshot (not reinstalled by the update script); if `./venv/bin/python -m playwright install chromium` reports missing, re-run it plus `sudo ./venv/bin/python -m playwright install-deps chromium`.

### Python version caveat
`.python-version` pins `3.10`, but the VM only has Python 3.12, which `main.py` explicitly accepts (it allows 3.10/3.11/3.12). Use the system `python3` (3.12); do not fight the pin.

### Running the CLI bot
- `./venv/bin/python main.py`
- On first run it generates `config.toml` from `utils/.config.template.toml` by **interactively prompting on stdin** for any unset/invalid values. In a non-interactive/cloud shell this will hang. Provide a complete `config.toml` up front (it is gitignored) so no prompts fire. Redirect `< /dev/null` only if you have already supplied every required value.
- Required config that cannot be faked for a real end-to-end run: Reddit **script**-app credentials (`client_id`, `client_secret`, `username`, `password`) under `[reddit.creds]`. Without valid creds the run stops at `Invalid credentials` right after `Logging into Reddit` — everything before that (ffmpeg check, TOML validation, praw login attempt) is proof the env works.
- Default TTS is `tiktok`, which aborts unless `[settings.tts].tiktok_sessionid` is set. For credential-free local testing set `voice_choice = "googletranslate"` (free gTTS) or `pyttsx`.
- `ffmpeg` is preinstalled on PATH, so `utils/ffmpeg_install.py` passes silently. On first video render the bot downloads a background clip from YouTube via `yt-dlp` (needs network); it is cached under `assets/backgrounds/` afterward.

### Running the Flask GUI
- `./venv/bin/python GUI.py` serves on `http://localhost:4000`.
- `GUI.py` calls `webbrowser.open()` on startup; in headless it spawns a desktop Chrome that spams harmless `dbus`/`gpu`/`UPower` errors to the log. These are **not** app errors — the Flask server itself works (returns HTTP 200).
- The GUI reads `config.toml` on the `/settings` route, so a valid `config.toml` must exist first (run the CLI once or create it manually).
- Not every `config.toml` key is exposed in the GUI form (`GUI/settings.html` hard-codes a subset — e.g. `channel_name` is absent, but `subreddit`, `theme`, `voice_choice`, etc. are present). Saving the settings form writes back to `config.toml` via `tomlkit`.

### Lint
- `./venv/bin/black --check . --line-length 101`
- `./venv/bin/isort . --check-only --diff --profile black`
- Note: with current `black` (26.x, matching CI's unpinned install) a few repo files (`main.py`, `utils/settings.py`, `TTS/aws_polly.py`) are flagged purely due to black-version formatting drift, not real issues. isort passes.
