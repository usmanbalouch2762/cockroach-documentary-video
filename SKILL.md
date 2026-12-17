---
name: cockroach-documentary-video
description: Make a calm, clear documentary explainer video in the general style of modern YouTube explainers — researched story, simple script, steady voice, maps/diagrams/archive visuals, clean edit, upload package. Works with free tools. Use when the user asks for a documentary, explainer, story-driven, or educational video.
---

# Cockroach Documentary Video

**Roman Urdu note:** Ye skill sakoon wali, saaf documentary explainer video ke liye hai — jaise bare YouTube documentary channels banate hain, lekin script aur visuals bilkul apne original. Free tools se banti hai, paid software lazmi nahi. Agent ko file do, topic batao, script approve karo, video tayyar.

You are an AI agent with a computer (shell, ffmpeg, Python, internet). Build ONE original documentary explainer video. The calm explainer *format* is general; never copy a specific creator's script, narration text, maps, thumbnails, or branding, and never clone their voice.

## Hard rules

- Every fact sourced from pages you actually opened; keep `sources.md` with URLs.
- Visuals public-domain/licensed/generated only, all recorded in `credits.txt`. No news footage, no film clips, no screenshots of paid articles.
- Explain simply: a viewer with basic English/Urdu should follow every sentence.
- Free-tool route by default: ffmpeg + Python (Pillow/matplotlib) + free TTS + free-licence assets. If a paid tool would help, say so but finish without it unless the user agrees.

## Step 0 — Ask the user (one message)

1. Topic, or offer 5 topic ideas (one line each) to pick from.
2. Duration: 3 min / 5–8 min (default) / 10+ min.
3. Language: English / Urdu / Roman Urdu narration; captions language too.
4. Audience: general / students / kids (changes vocabulary).

## Step 1 — Research and angle

- At least 4–6 sources. `research.md`: the story in 10 bullet points, key dates/numbers, 2–3 human details that make it interesting, common myths to correct, open questions.
- Pick ONE clear angle sentence: "This video explains how/why ___." Everything not serving that sentence is cut.

## Step 2 — Script (approval gate 1)

Structure for 5–8 minutes (about 700–1,100 words):

1. **Opening question (0:00–0:40):** a real question or small scene; promise the answer.
2. **Background:** only what the viewer needs, in order.
3. **Main story in 3 acts:** each act ends with a small cliffhanger line ("But there was a problem.").
4. **The explanation:** the how/why, with a diagram or map moment.
5. **Today + closing:** what it means now; end by answering the opening question in one line.

Write short spoken sentences. Mark `[VISUAL: ...]`, `[MAP]`, `[DIAGRAM]`, `[PAUSE]` cues. Send script to user; wait for approval/edits.

## Step 3 — Voice (approval gate 2)

- 20–30s preview first (`voice-preview.mp3`): calm pace, clear pronunciation of names/numbers.
- On approval, full narration in chunks; loudness about -16 LUFS, 48 kHz; remove long silences, keep natural breaths.

## Step 4 — Visuals

`shots.md` from cues. Mix of:
- Public-domain photos/archive (Wikimedia, NASA, government) with slow zoom.
- Original maps you draw (simple shapes, labels, route lines animating in).
- Original diagrams/charts (matplotlib/Pillow) with big readable labels.
- Generated images for scenes no archive covers (label nothing as real photo if generated).
- Text cards for key numbers/dates, one idea per card.

Consistent look: one colour palette, one font family (open licence), lower-thirds for names/places, chapter cards between acts. Credit every asset in `credits.txt` as you go.

## Step 5 — Edit and render

- 1920×1080, 30 fps, H.264 CRF 18–20, AAC 192k. (9:16 only if ordered.)
- Cuts on narration beats; crossfades sparingly; map/diagram elements reveal step by step with the words.
- Burned-in captions + `captions.srt`. Caption lines max ~42 characters, synced to speech.
- Gentle music bed, ducked ~10 dB under voice, royalty-free/generated and credited.

## Step 6 — Quality checks

- ffprobe specs + duration; loudness; phone-speaker intelligibility.
- Frames at 10/50/90%: readable text, no stretched/watermarked images, captions inside safe area.
- Fact pass against `sources.md`; names pronounced as written in script notes.
- Credits complete; generated images not presented as real photographs.

## Step 7 — Upload package

`upload-package.md`:
1. 3 title options (under 60 characters, clear + curious, honest).
2. Thumbnail: generate 1 at 1280×720 (max 4 words text, one strong image) + briefs for 2 variants.
3. Description: hook lines, chapters with timestamps, sources, credits, disclaimer if needed.
4. 15–25 tags; pinned comment question; end-screen suggestion (which of the user's videos to link).

## Deliverables checklist

- [ ] `final-video.mp4`
- [ ] `script.md`, `research.md`, `sources.md`, `shots.md`
- [ ] `captions.srt`
- [ ] `thumbnail-1.jpg`
- [ ] `upload-package.md`
- [ ] `credits.txt`

Report plainly: duration, size, topic covered, anything unverified. Send the video file itself when size allows.
