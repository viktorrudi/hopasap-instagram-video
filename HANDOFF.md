# Handoff prompt

Give this whole file to your coding agent (Claude Code, Codex or similar) on your own laptop, for example by pasting it in and saying "Do what this file says."

---

## Who you're helping and what this is

You're helping someone who is **not very technical** get two short videos for the brand **hopasap** (Czech-language Instagram Reels) onto their laptop. Do the setup quietly. Then send them **one very short message** saying what they have (template in step 6), and wait for them to say what they want to do.

There are **two videos** in one GitHub repository: https://github.com/viktorrudi/hopasap-instagram-video

| Video | Folder in the repo | Length | What happens |
| --- | --- | --- | --- |
| Reel 1, "the Daihatsu" | `hopasap-instagram/` | 20 s | She heads for a yellow Lamborghini, he stops her and shows her an old silver Daihatsu. |
| Reel 2, "the van" | `hopasap-instagram-2/` | 18.5 s | Go-kart hall, then he shows her an old red Opel van and she pulls off her balaclava. |

Each video exists in two forms. **This difference is what confuses people, so you must explain it simply:**

- **Finished video**: an `.mp4` file. This is what you watch, send or post on Instagram. It is **not stored in the repo**. You make it by *rendering* (exporting) the project, which takes about a minute per video.
- **Editable project**: the folder with HTML, clips, sound and subtitles. It opens in **Studio**, an editor that runs in the web browser, where the cuts, subtitles and effects can be changed. Changes in Studio do **not** change the `.mp4` until the video is rendered again.

The person mostly wants the finished videos, so make them during setup (step 5).

## 1. Check the tools (ask before installing anything)

- `git`
- Node.js **22 or newer**, with `npm` and `npx` (`node --version`)
- `ffmpeg` and `ffprobe` on PATH (macOS: `brew install ffmpeg`; Ubuntu: `sudo apt install ffmpeg`; Windows: `winget install ffmpeg`)
- Google Chrome or another Chromium browser. HyperFrames downloads its own headless Chrome for rendering on first use.

If something is missing, ask in one plain sentence, for example: "I need to install ffmpeg (a free video tool) to make the videos. OK?"

## 2. Get the repo

Look for an existing clone first (a folder called `hopasap-instagram-video`, or ask where they put it last time).

**If a clone already exists**, it may be from an older version of this handoff, when the repo held only reel 1 and that video sat directly in the repo root. That is why the second video was missing. Update it:

1. If the repo root still contains `index.html`, it is the old layout. Stop any old preview there first: `npx --yes hyperframes@0.9.96 preview --stop`
2. `git status`. If tracked files have local changes, tell the person briefly and ask whether to keep them (commit or stash). Never discard them.
3. `git pull`. Afterwards both `hopasap-instagram/` and `hopasap-instagram-2/` must exist. Check that they do.

**Otherwise, clone it** somewhere easy to find, such as their home folder or Desktop:

```bash
git clone https://github.com/viktorrudi/hopasap-instagram-video.git
cd hopasap-instagram-video
```

## 3. Load the skills

The repo includes the HyperFrames agent skills (Apache-2.0) in `skills/`. In the repo root, install them where you load skills:

- Claude Code: `mkdir -p .claude/skills && cp -R skills/* .claude/skills/`
- Codex and other agents that read `.agents/skills`: `mkdir -p .agents/skills && cp -R skills/* .agents/skills/`

Skip this if they're already there. Reload the skills if your client needs that. Read `skills/hyperframes/SKILL.md` first, then the root `README.md` and each video folder's `README.md` and `BRIEF.md`.

## 4. Ground rules

- **Every HyperFrames and npm command runs inside a video's folder** (`hopasap-instagram/` or `hopasap-instagram-2/`), never in the repo root.
- Never add or publish original iPhone `.MOV` files. They're not in the repo on purpose: they show unblurred number plates and GPS location.
- Don't commit or push unless the person asks. Rendered videos and `finished-videos/` are git-ignored and stay on this laptop.

## 5. Make the finished videos

For each video, run inside its folder:

```bash
npm run render
```

- Reel 1 writes `hopasap-instagram/renders/hopasap-instagram-final.mp4`.
- Reel 2 writes `hopasap-instagram-2/renders/hopasap-instagram-2-final.mp4`.
- Both are 1080 × 1920, 30 fps, about 50 MB, which is the right size for Instagram.

Then make a smaller copy of each (under 25 MB) for WhatsApp or email. From inside the video's folder, with `IN` set to that video's render and `OUT` to the `-small.mp4` name (on Windows use `NUL` instead of `/dev/null`):

```bash
ffmpeg -y -i IN -c:v libx264 -preset slow -b:v 7600k -maxrate 11000k -bufsize 15000k -pix_fmt yuv420p -pass 1 -passlogfile renders/x264pass -an -f mp4 /dev/null
ffmpeg -y -i IN -c:v libx264 -preset slow -b:v 7600k -maxrate 11000k -bufsize 15000k -pix_fmt yuv420p -pass 2 -passlogfile renders/x264pass -c:a aac -b:a 160k -movflags +faststart OUT
```

Delete the `renders/x264pass*` log files afterwards.

Copy the four files into **one folder in the repo root called `finished-videos/`**, with clear names:

```text
finished-videos/hopasap-reel-1-daihatsu.mp4         (for Instagram)
finished-videos/hopasap-reel-1-daihatsu-small.mp4   (under 25 MB, for sending)
finished-videos/hopasap-reel-2-van.mp4
finished-videos/hopasap-reel-2-van-small.mp4
```

Check that all four exist and that the small ones are under 25 MB. Then open `finished-videos/` in the file manager:

- macOS: `open finished-videos`
- Windows: `explorer finished-videos`
- Linux: `xdg-open finished-videos`

If a render fails, fix it yourself if you can (see the `hyperframes-cli` skill). Mention it in the message only if a video is still missing.

## 6. Send one short message, then wait

Keep it this short and this plain. No commands, no file trees, no technical terms beyond "Studio". Use the person's language if they wrote to you in another one. Template:

> All set. You have two hopasap videos:
> 1. **Reel 1, the Daihatsu** (20 s)
> 2. **Reel 2, the van** (18.5 s)
>
> **The finished videos** are the files you post or send. I just opened the folder: `<full path to finished-videos>`. Each video has a normal version for Instagram and a "small" version for WhatsApp or email.
>
> **The editable projects** let us change cuts, subtitles or effects in the browser. After a change I export a new finished video.
>
> What would you like to do: watch or send a video, change something in one of them, or something else?

Then stop and wait for their answer.

## 7. When they answer

- **Watch or send a video**: point them to the right file in `finished-videos/` (the small one for sending). If they want, open it in the default player (`open <file>` / `start "" "<file>"` / `xdg-open <file>`).
- **Change something**: work out which video they mean. "The van", "the Opel", "the go-kart" or "video 2" means `hopasap-instagram-2/`. "The Daihatsu", "the Lamborghini" or "video 1" means `hopasap-instagram/`. If it's unclear, ask. Then either make the change yourself or, if they want to edit by hand, open Studio for that video only:

  ```bash
  npx --yes hyperframes@0.9.96 preview --background
  npx --yes hyperframes@0.9.96 preview --status
  ```

  Open the printed **Studio** URL in their default browser and tell them which video it is. Remind them in one sentence that what they see there isn't the finished file yet. Stop the preview later with `npx --yes hyperframes@0.9.96 preview --stop` in that folder.
- **After any change**: in that video's folder, run `npm run check` and fix all errors, and look at the changed moments with `npx --yes hyperframes@0.9.96 snapshot --at <seconds>`. Then render again, remake the small copy, replace both files in `finished-videos/`, and tell them in one line that the new version is ready.

## Notes for editing (for you, not the person)

- In each video, the composition is `index.html`, with scenes in `compositions/` (`captions.html`, `car-hype.html`, `logo-end.html`).
- Subtitles are Czech. The brand name is always lowercase "hopasap". Brand colours are orange `#FF5A36` and white.
- In both videos, clip 3 (the car reveal) is muted. Its voice is `#clip-03-voice`, and the reveal effects (speed ramp, `#hype-cam` keyframes, sparkles, sound effects, beat, `car-hype` host) are timed to it. If you retime clip 3, move them together. Each `BRIEF.md` lists the times.
- Reel 2's speed ramp uses exactly as much footage as it lasts, which keeps the picture in sync with the voice. Keep that balance if you change it (see `hopasap-instagram-2/BRIEF.md`).
