# Image Format Converter

A lightweight, single-page image conversion tool that runs entirely in the browser. Upload an image, preview it, resize it if needed, choose an output format, and download the converted file without sending the image to a server.

## Features

- Drag-and-drop or click-to-upload image input
- Live preview of the selected image
- Export to PNG, JPG, WebP, AVIF, SVG, or PDF
- Adjustable quality for supported formats
- Optional custom resize controls
- Aspect ratio locking while resizing
- File size, input type, dimension, and output information display
- Private local conversion using browser APIs

## Tech Stack

- HTML5
- CSS3
- Vanilla JavaScript
- Canvas API
- Blob and Object URL APIs

## Project Structure

```text
.
+-- index.html
`-- README.md
```

## Getting Started

No build tools or dependencies are required.

1. Open the project folder.
2. Open `index.html` in a modern browser.
3. Upload an image and choose the desired export settings.
4. Click **Convert Image**.
5. Click **Download** to save the converted file.

## Supported Formats

### Input

The file picker accepts browser-supported image files, including common formats such as:

- JPG / JPEG
- PNG
- WebP
- GIF
- BMP
- SVG

Actual input support depends on the browser's image decoding capabilities.

### Output

- PNG
- JPG
- WebP
- AVIF
- SVG
- PDF

Some output formats, especially AVIF, may depend on browser support for `canvas.toBlob()`.

## How It Works

The app loads the selected image with `createImageBitmap()`, draws it to a hidden `<canvas>`, then exports the canvas content as the selected format. SVG output wraps a generated PNG data URL inside an SVG file, and PDF output creates a simple one-page PDF containing the converted image.

## Privacy

All conversion happens locally in the user's browser. The project does not upload images to a server and does not require an internet connection after the page is opened.

## Browser Compatibility

Use a current version of Chrome, Edge, Firefox, or another modern browser. Format support can vary by browser, so if one export type fails, try PNG, JPG, WebP, SVG, or PDF.

This project tested using [TestGrid.io](https://testgrid.io)
