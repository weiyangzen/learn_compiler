# Research: sources/linux/drivers/video/fbdev/core/cfbimgblt.c

## Purpose
This file exports the generic packed-pixel image blit operation for I/O-memory framebuffers. It wraps the shared bitmap/color image drawing implementation in `fb_imageblit.h`.

## Important APIs and Data Structures
The exported API is `cfb_imageblit(struct fb_info *p, const struct fb_image *image)`. It consumes `struct fb_image` fields for destination, size, depth, foreground/background colors, and source data. Bit-addressed writes are provided by `cfbmem.h`.

## Control Flow
`cfb_imageblit()` exits when the framebuffer is not running, warns once if called for a virtual/system-memory framebuffer, invokes `fb_sync()` when present, and delegates to `fb_imageblit()` for 1-bpp and color image rendering.

## Dependencies
The file depends on fbdev core types, I/O-memory accessors, `fb_imageblit.h`, and optional low-bpp pixel reversal through `CONFIG_FB_CFB_REV_PIXELS_IN_BYTE`.

## Integration Points
I/O-memory fbdev drivers use this helper directly or through default I/O-memory helper macros. fbcon uses it for glyph drawing when using the bitblit console backend.

## Risks
The wrapper only diagnoses, not prevents, use on virtual framebuffers. Rendering correctness depends on the complex packed-pixel paths in `fb_imageblit.h`, including endian and low-bpp ordering. Missing `fb_sync()` support on hardware requiring serialization can produce stale or torn output.

## Test and Build Signals
Build coverage requires `CONFIG_FB_CFB_IMAGEBLIT`. Runtime signals include correct fbcon glyph rendering, 1-bpp foreground/background expansion, color image blits, clipping, low-bpp reversed-pixel behavior, and no drawing while the framebuffer is stopped.
