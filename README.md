# ✎ noted.

A dreamy little notes app in a taro milk jelly palette. It runs entirely in your browser: one HTML file, no build step, no dependencies, and no account needed.

![noted. screenshot](screenshot.png)

## Features

- **Create, edit and delete notes** with a title and content
- **Search** across titles, content and tags as you type
- **Tags** to organise notes, with click-to-filter tag chips
- **Pin** your favourite notes (♡) to keep them at the top
- **Dark mode** that remembers your choice and follows your system setting by default
- **Undo delete** with a friendly "Poof!" toast
- **Export / Import** your notes as a JSON backup
- **Timestamps** showing when each note was last edited
- **Word count** in the editor
- **Auto-saving** to your browser's localStorage, so notes are still there when you come back
- **Whimsical touches** like sparkle bursts, floating clouds, tilted note cards, and bouncy buttons (animations switch off if your device prefers reduced motion)

## Getting started

No installation needed.

1. Clone or download this repo:
   ```bash
   git clone https://github.com/thatohatsii9-debug/note-app.git
   ```
2. Open `index.html` in your browser.

That's it.

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| `Ctrl` / `Cmd` + `Enter` | Save the current note |
| `/` | Jump to search |
| `Esc` | Clear search (while in the search box) |

## Where are my notes stored?

Notes are saved in your browser's `localStorage`, so they stay on your device and are never sent anywhere. Because of that:

- Notes don't sync between browsers or devices
- Clearing your browser data will delete them

Use **Export** now and then to keep a backup, and **Import** to restore it or move notes to another browser.

## Colour palette

| Colour | Hex |
| --- | --- |
| Lilac | `#C3B3D4` |
| Mist | `#EDE8ED` |
| Cream | `#FAEECD` |
| Orchid | `#DACADD` |

## Built with

- HTML, CSS and vanilla JavaScript
- [Fraunces](https://fonts.google.com/specimen/Fraunces) and [Nunito](https://fonts.google.com/specimen/Nunito) from Google Fonts (falls back to system fonts when offline)

## Host it for free

Since it's a single `index.html`, it works on GitHub Pages: go to **Settings → Pages**, choose the `main` branch and the `/ (root)` folder, and save. Your app will be live at `https://thatohatsii9-debug.github.io/note-app/`.

## Ideas for the future

- Note colours you can choose yourself
- Markdown support
- Sorting options
