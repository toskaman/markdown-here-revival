# <img src="extension/images/md_fucsia.svg" alt="MDHR Logo" height="24" width="24" align="bottom"> Markdown Here Revival — Thunderbird 128–170 Edition

[![CI](https://github.com/toskaman/markdown-here-revival/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/toskaman/markdown-here-revival/actions/workflows/ci.yml)
[![Latest release](https://img.shields.io/github/v/release/toskaman/markdown-here-revival?display_name=tag&sort=semver)](https://github.com/toskaman/markdown-here-revival/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/toskaman/markdown-here-revival/total)](https://github.com/toskaman/markdown-here-revival/releases)
[![License: MIT](https://img.shields.io/github/license/toskaman/markdown-here-revival)](https://github.com/toskaman/markdown-here-revival/blob/main/LICENSE)
[![Thunderbird 128-170](https://img.shields.io/badge/Thunderbird-128--170-blue?logo=thunderbird&logoColor=white)](https://github.com/toskaman/markdown-here-revival#compatibility)

> :cn: [中文版本 (Chinese)](README.zh-CN.md)

Write email in Markdown, render it as styled HTML before sending.

GFM tables, syntax highlighting, LaTeX math, emoji autocomplete, and a live preview pane — all inside Thunderbird.

---

> **A note from the previous maintainer (vrpolice):** I've long sought an elegant way to write well-formatted emails. I've tried many email clients over the years, and the Markdown Here Revival plugin for Thunderbird is by far the most satisfying solution I've found. Unfortunately, the original developer is no longer maintaining it. To keep it working on newer Thunderbird versions, I made minimal compatibility fixes with the help of AI. This is a stopgap — I very much hope that a developer with similar needs will pick this up and maintain it more professionally. If that's you, please reach out or just fork the project.
>
> **Disclaimer:** This is an independent fork, maintained separately from the upstream project. Bug reports and feature requests should be directed to this fork's [issue tracker](../../issues), not to the original authors. The upstream maintainers are not responsible for any changes or issues introduced here. If the original authors have concerns, they are welcome to [reach out](../../issues).
>
> **Current maintainer:** [Copper](https://github.com/toskaman) now maintains this fork at [toskaman/markdown-here-revival](https://github.com/toskaman/markdown-here-revival) — Thunderbird 162 hardening and a dark-adaptive preview pane included. The previous fork by [vrpolice](https://github.com/vrpolice/markdown-here-revival) remains available on GitHub.
>
> **Scope:** This repository is a maintenance update of this fork for current Thunderbird versions (128–170) only. It is not a takeover of Markdown Here, Markdown Here Revival, or the previous fork, and it does not speak for upstream. Full credit stays with the original authors (see Acknowledgements).

---

## Project History

This codebase spans over a decade and three generations of maintainers.

### 1st Gen: [Markdown Here](https://markdown-here.com/) by Adam Pritchard (~2012–2019)

Adam Pritchard created the original Markdown Here, a cross-browser extension for Chrome, Firefox, and Thunderbird that rendered Markdown to HTML on the fly. It was widely used, but maintenance ceased around 2019 and attempts to reach the author were unsuccessful.

### 2nd Gen: [Markdown Here Revival](https://gitlab.com/jfx2006/markdown-here-revival) by Rob Lemley / JFX (2021–2025)

Rob Lemley forked the project to focus on Thunderbird exclusively. He removed browser support to reduce maintenance, rewrote the Thunderbird integration (from XUL/XPCOM to MailExtensions APIs), and introduced:

- A **live preview split pane** via the `ex_customui` experiment API
- **Notification bar** integration for update alerts
- **13 language** translations
- Modern build tooling and dependency management

Versions 4.0.0 through 4.0.12 supported Thunderbird 128–150.

### 3rd Gen: [vrpolice fork](https://github.com/vrpolice/markdown-here-revival) (2026)

Thunderbird 157 shipped on September 30, 2026. The upstream project's `strict_max_version` was capped at `150.*`, preventing installation on Thunderbird 151 and newer.

That fork declares compatibility through **Thunderbird 170**. The compose editor and send methods were checked against the Thunderbird 161.0 source. Later versions depend on Thunderbird retaining these internal interfaces.

### 4th Gen: This Project — [Copper](https://github.com/toskaman) (2026–)

Copper now maintains the project at [github.com/toskaman/markdown-here-revival](https://github.com/toskaman/markdown-here-revival): Thunderbird 162 hardening, an adaptive dark preview pane, and this repository, releases, and documentation. The extension ID is unchanged so settings carry over. Because the update URL changed, installs from 4.0.36 or earlier need one manual install of 4.0.37 (see Installation below).

---

## Compatibility

| Extension version | Thunderbird version |
|-------------------|---------------------|
| 4.0.33 – 4.0.37 | **128.0 – 170.\*** |
| 4.0.30 – 4.0.32 | 128.0 – 160.* |
| 4.0.29 | 128.0 – 156.* |
| 4.0.27 – 4.0.28 | 128.0 – 155.* |
| 4.0.25 – 4.0.26 | 128.0 – 154.* |
| 4.0.21 – 4.0.24 | 128.0 – 153.* |
| 4.0.19 – 4.0.20 | 128.0 – 152.* |
| 4.0.13 – 4.0.18 | 128.0 – 151.* |
| 4.0.0 – 4.0.12 | 128.0 – 150.* |

*Thunderbird only. Browser-based email (Gmail, Outlook, Yahoo Mail) is not supported.*

---

## Installation

### Install from XPI

On 4.0.36 or earlier, manually install 4.0.37 or newer once. Thunderbird then checks GitHub Releases for updates according to your add-on update settings.

1. Download `markdown-here-revival.xpi` from the [Releases](../../releases) page
2. Open Thunderbird → Menu → **Add-ons and Themes**
3. Click the gear icon → **Install Add-on From File...**
4. Select the `.xpi` file

### Prerequisite

Make sure Thunderbird is set to compose in HTML:

> **Account Settings** → **Composition & Addressing** → uncheck the plain-text option

---

## Usage

1. Compose an email in Markdown. For example:

   ```
   **Hello** `world`.

   ```javascript
   alert('Hello syntax highlighting.');
   ```

   You can write $E=mc^2$ math here too.
   ```

2. Click the MDHR icon in the format toolbar (or press `Ctrl+Alt+M`)
3. Your Markdown renders into styled HTML in real time
4. Send — your recipients see exactly what you previewed

### Replying & Forwarding

Reply as normal. Quoted content (`<blockquote>`) is automatically excluded from Markdown rendering.

### Revert to Markdown

Click the toolbar button again to toggle back to raw Markdown. Note: edits made in the rendered HTML view will be lost.

---

## Features

- **Live preview split pane** (Modern mode) — preview updates as you type
- **Classic mode** — toggle Markdown/HTML directly in the editor
- **GFM tables**
- **Syntax highlighting** (highlight.js, 100+ languages)
- **LaTeX math** (TeXZilla or CodeCogs)
- **Emoji autocomplete** (`:smile:` → 😄)
- **Smart typography** (curly quotes, em-dashes, ellipses)
- **Bug/issue auto-linking** (`#123` → clickable link)
- **13 UI languages**

---

## Building

```bash
git clone https://github.com/toskaman/markdown-here-revival.git
cd markdown-here-revival
npm install
make vendored     # bundle vendor dependencies
npm run build
```

The build requires Python 3. Attach both `markdown-here-revival.xpi` and `updates.json` from the same build in `web-ext-artifacts/` to the `v<version>` GitHub release before marking it Latest. The manifest includes the XPI's SHA-256 hash. Never replace the XPI alone.

Prerequisites: Node.js 22+, make, python3.

---

## License & Copyright

This project incorporates code from multiple sources. Each component is licensed separately:

### Code — MIT License

```
Copyright (c) 2012–2019 Adam Pritchard
Copyright (c) 2021–2025 Rob Lemley
Copyright (c) 2026 vrpolice
Copyright (c) 2026 Copper
```

All source code in `extension/` (excluding icons) is licensed under the **MIT License**. See [LICENSE](LICENSE) for the full text.

The MIT License permits unrestricted use, modification, distribution, and sublicensing (including in proprietary software), provided the above copyright notice and license text are retained.

### Icons — Mozilla Public License v2

```
Copyright (c) Gregory K.
```

Icon files in `extension/images/` are licensed under the **Mozilla Public License v2**. See [LICENSE.images](LICENSE.images) for the full text.

MPL-2.0 is a file-level copyleft license: modifications to MPL-licensed source files must be shared under MPL; new files may use other licenses.

### Third-party Dependencies

`extension/vendor/` and `extension/highlightjs/` contain bundled third-party libraries (marked, turndown, DOMPurify, highlight.js, etc.), each under its own license. They are copied from `node_modules/` when running `make vendored`.

---

## Acknowledgements

- **Adam Pritchard** — creator of [Markdown Here](https://markdown-here.com/) ([GitHub](https://github.com/adam-p/markdown-here))
- **Rob Lemley (JFX)** — creator of [Markdown Here Revival](https://gitlab.com/jfx2006/markdown-here-revival), bringing it to modern Thunderbird
- **vrpolice** — previous fork maintainer, Thunderbird 151+ compatibility ([GitHub](https://github.com/vrpolice/markdown-here-revival))
- **Copper** — current maintainer, Thunderbird 162 hardening and dark preview pane ([GitHub](https://github.com/toskaman))
- **Gregory K.** — new icons for MDHR 4.0
- **Cliff Brake** — compatibility fixes for Thunderbird 148+ in v4.0.12
- All translators and community contributors

---

*This is not the official Markdown Here Revival repository. The official project is hosted on [GitLab](https://gitlab.com/jfx2006/markdown-here-revival). The previous fork by [vrpolice](https://github.com/vrpolice/markdown-here-revival) is on GitHub; this fork is maintained by [Copper](https://github.com/toskaman).*
