# Audio Library

A minimal, black-and-white library and player for a folder of recordings. Open a folder, then listen, tag, like, sort and build playlists. It's a single HTML file with nothing to install, no server and no account.

## Use it

**Open it here: https://vidanamario.github.io/audio-library/**

1. Open the link above in Chrome or Edge. To work offline, you can instead download `index.html` and open that.
2. Click **Choose folder** and pick a folder of audio files. Subfolders are included.
3. Start sorting.

Next time, the app offers to reopen the same folder with one click.

**Formats:** MP3, M4A/AAC, WAV, FLAC, OGG, Opus and WebM. AIFF, CAF and WMA files are listed, but most browsers can't play them.

**Browsers:** Chrome and Edge give the best experience, because they remember the folder. Firefox and Safari work too, but you pick the folder again each visit. Your tags are kept either way.

## What it does

- **Library:** name, recording date, length and format for every file. Sort by date, name, length, last played, times played, file size or format. Search ignores accents.
- **Player:** play/pause, previous/next, seek, volume and speed (0.75× to 2×). It plays the next recording automatically and stays visible while you browse.
- **Tags:** make your own. Create, rename or delete tags at any time. A recording can have any number of tags and shows up in every matching list. Tag or untag with one click on the row, in the player, or with each tag's own shortcut key.
- **Smart lists:** one per tag, plus Liked, Untagged, Recently played and All recordings. They update as you tag.
- **Filters that combine:** liked, any set of tags, length range and date range. For example, liked recordings that also have a given tag.
- **Custom playlists and renaming:** renaming changes the name shown in the app only.

## Keyboard

| Key | Action |
|---|---|
| Space | Play / pause |
| → / ← | Next / previous recording |
| Shift + → / ← | Skip 10 s forward / back |
| ↓ / ↑, Enter | Move selection, play it |
| Tag keys | Toggle that tag on the selected recording. New tags get 1–9 automatically. |
| L | Like / unlike |
| R | Rename |
| ] / [ | Next / previous list in the sidebar |
| / | Search |
| M | Mute |
| ? | All shortcuts |

**Changing tag keys:** press `?` (or click a tag's key in the sidebar), click the key next to a tag, then press any letter, number or symbol. Backspace removes it, and Esc cancels. If another tag already uses that key, the key moves to the new tag. Keys the app already uses (Space, L, R, M, /, ?, [, ]) can't be assigned.

## Your files and data

- **Your audio is never uploaded, moved, renamed or modified.** The app only reads it.
- **Tags, likes, playlists and settings are saved in your browser** (localStorage). Use **Export backup** in the sidebar to save a copy, and **Restore backup** to load it in another browser or on another computer. Clearing your browser's site data erases them.
- **Each recording is tracked by a fingerprint of its content**, not its filename. Renaming or moving a file keeps its tags. Editing the audio itself (for example trimming it) makes it a new recording.
- **Recording date:** taken from the file's metadata when it has one (M4A/MP4, such as iPhone Voice Memos). Otherwise the file's modified date is used.
