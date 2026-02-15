# scripts

A collection of handy local scripts built by teapot & teapotexperimentsbot 🧪

## Tools

### tinify

Local image compressor — a TinyJPG/TinyPNG replacement that runs entirely on your machine.

**Dependencies:** `brew install mozjpeg pngquant oxipng`

**Usage:**
```bash
tinify photo.jpg                    # → photo_tiny.jpg
tinify *.png --quality 90           # higher quality
tinify images/ --output compressed/ # whole folder → new dir
tinify photo.jpg --replace          # overwrite original
```

Uses mozjpeg for JPEG and pngquant+oxipng for PNG. Typical savings: ~60%.

## Install

Symlink any script to your PATH:
```bash
ln -sf ~/Projects/scripts/tinify /opt/homebrew/bin/tinify
```
