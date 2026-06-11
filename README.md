# Nudge

> *Leave a mark they'll feel.*

Nudge is a lightweight, single-file web tool for embedding hidden messages into text. It generates steganographic or visually-hidden payloads that can be pasted into HTML pages, Markdown documents, Word files, or plain text — messages that humans won't notice, but that AI models, screen readers, or anyone inspecting the source can discover.

---

## ✨ Features

- **Two hiding modes**
  - **☽ Whisper** — Hidden in plain sight. The message lives in the source (HTML comments, transparent spans, thin-space tags) and is discoverable by anyone who looks.
  - **👻 Ghost** — Steganographic encoding using zero-width Unicode characters (`U+200B`, `U+200C`, `U+200D`). Invisible even under casual inspection.

- **Four output formats**
  - **HTML / Web Page** — Transparent, zero-dimension `<span>` (Whisper) or zero-width encoded `<span>` (Ghost).
  - **Markdown / GitHub** — HTML comment block (Whisper) or inline zero-width string (Ghost).
  - **Word / Rich Text** — RTF snippet with white 0.5pt text (Whisper) or zero-width string (Ghost).
  - **Plain Text** — Thin-space bracketed tag (Whisper) or pure zero-width characters (Ghost).

- **Copy-to-clipboard** with visual feedback.
- **Live preview** showing what a human actually sees (nothing).
- **Keyboard shortcut** — `Ctrl+Enter` to generate.
- **Zero dependencies** — everything is in a single `index.html` file.

---

## 🚀 Getting Started

No build step. No install. Just open the file.

```bash
# Clone or download the repository, then:
open index.html
# — or on Windows —
start index.html
```

Or serve it locally:

```bash
npx -y serve .
```

Then visit `http://localhost:3000`.

---

## 🔧 How It Works

### Whisper Mode

Embeds the raw message text using format-specific tricks that make it **visually invisible** but present in the source:

| Format    | Technique                                              |
|-----------|--------------------------------------------------------|
| HTML      | `<span>` with `color:transparent; font-size:0; position:absolute; overflow:hidden` |
| Markdown  | `<!-- nudge: your message -->` HTML comment            |
| Word/RTF  | RTF snippet — white, 0.5pt Calibri text                |
| Plain     | Message wrapped in thin-space (`U+2009`) brackets      |

### Ghost Mode

Converts each character to its 8-bit binary representation, then maps:

| Binary Digit | Unicode Character             |
|--------------|-------------------------------|
| `0`          | Zero-Width Space (`U+200B`)   |
| `1`          | Zero-Width Non-Joiner (`U+200C`) |
| *separator*  | Zero-Width Joiner (`U+200D`) |

The result is a string of completely invisible characters that can be pasted anywhere.

---

## 📁 Project Structure

```
nudge/
├── index.html    # The entire application — markup, styles, and logic
├── test.html     # A scratch page for testing pasted nudge output
├── claude.md     # AI coding guidelines for contributors
└── README.md     # You are here
```

---

## 🧪 Testing

Open `test.html` in a browser. Paste any generated nudge output into the page body and verify:

1. **Nothing renders visually** for the end user.
2. **View Source** or DevTools reveals the hidden payload.
3. For Ghost-mode output, the zero-width characters are present in the DOM.

---

## 💡 Use Cases

- Watermark content with invisible attribution.
- Leave easter eggs for developers or AI assistants reading a page.
- Embed metadata or provenance signals in documents.
- Send subtle, hidden affirmations to anyone (or anything) parsing the source.

---

## ⚠️ Limitations

- Ghost mode encodes each character into 8 zero-width characters + a separator, so long messages produce large (but invisible) strings.
- Whisper mode in Markdown relies on HTML comments, which some renderers may strip.
- RTF output (Word/Whisper) requires a rich-text-aware editor to remain hidden.
- Zero-width characters may be stripped by some platforms (e.g., certain chat apps or CMS sanitizers).

---

## 🛠️ Tech Stack

| Layer  | Technology |
|--------|------------|
| Markup | HTML5      |
| Style  | Vanilla CSS (custom properties, dark theme, ambient gradients) |
| Logic  | Vanilla JavaScript (ES2017+, IIFE) |
| Fonts  | [Inter](https://fonts.google.com/specimen/Inter), [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono) via Google Fonts |

---

## 📄 License

This project does not currently specify a license. Contact the author for usage terms.

---

<p align="center"><sub>built with quiet intent</sub></p>
