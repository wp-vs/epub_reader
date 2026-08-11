# EPUB Reader

A fast, private EPUB reader that runs entirely in your browser. It is a single
HTML file with no dependencies, no build step, and no server — your books are
never uploaded anywhere.

## Usage

Open `index.html` in any modern browser (Chrome, Edge, Firefox 113+, or
Safari 16.4+), then either click **Open…** or drag & drop a `.epub` file onto
the page.

That's it. If you prefer serving it over HTTP (some browsers restrict
`localStorage` on `file://` URLs, which is used to remember your reading
position), run any static server from this directory, e.g.:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Features

- **Handles large files well** — an EPUB is a ZIP archive, and the reader only
  decompresses the chapter (and images) you are currently viewing, using the
  browser's native `DecompressionStream`. Opening a 150 MB book reads just a
  few kilobytes of metadata; chapters are unpacked on demand.
- **Table of contents** sidebar (EPUB 3 nav documents and EPUB 2 NCX are both
  supported), with the current chapter highlighted.
- **Remembers your position** per book — reopen the same book and you continue
  where you left off.
- **Light / Sepia / Dark themes** and adjustable text size.
- **Keyboard navigation**: `←` / `→` previous/next chapter, `t` toggles the
  table of contents, `o` opens a file.
- **Clickable progress bar** and chapter/percentage indicators.
- Internal links between chapters work; external links open in a new tab.
- Book scripts are stripped and content is rendered in a sandboxed iframe.

## Supported formats

EPUB 2 and EPUB 3 (`.epub`), including ZIP64 archives. DRM-protected books are
not supported.
