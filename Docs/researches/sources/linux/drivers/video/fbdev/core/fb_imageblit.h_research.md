# Research: sources/linux/drivers/video/fbdev/core/fb_imageblit.h

## Purpose
This header implements the shared packed-pixel image blit algorithms for fbdev helpers. It expands monochrome glyph bitmaps or copies color image data into framebuffer memory using backend-specific word accessors.

## Important APIs and Data Structures
The top-level inline API is `fb_imageblit(struct fb_info *p, const struct fb_image *image)`. Iterators include `struct fb_bitmap_iter`, `struct fb_color_iter`, and `struct fb_bitmap4x_iter`. Supporting helpers include `fb_bitblit()`, `fb_color_imageblit()`, `fb_bitmap4x_imageblit()`, `fb_bitmap1x_imageblit()`, `fb_bitmap_1ppw()`, `fb_bitmap_2ppw()`, `fb_bitmap_4ppw()`, and `fb_bitmap_imageblit()`.

## Control Flow
`fb_imageblit()` clips the image, initializes destination addressing and reversal state, then selects color-copy or 1-bpp bitmap expansion based on `image->depth`. Bitmap paths choose specialized packing depending on pixels per word and alignment, while color paths consume source pixel values directly.

## Dependencies
It depends on `fb_draw.h`, backend address accessors, fbdev palette lookup, framebuffer bpp/geometry, endian macros, and optional reversed pixel ordering. Source image data is provided through `struct fb_image`.

## Integration Points
`cfbimgblt.c` includes this header for I/O-memory drivers, and fbcon uses the resulting helper for glyph rendering through `bitblit.c`. System-memory drawing helpers can reuse the same algorithm with different memory accessors.

## Risks
This is one of the most bit-sensitive fbdev helpers: source bit order, destination bpp, endianness, palette expansion, and clipping all interact. Incorrect handling can corrupt adjacent pixels or render glyphs mirrored/inverted. Unsupported image depths must not be silently misinterpreted.

## Test and Build Signals
Build coverage comes through cfb/sys imageblit helper compilation. Runtime signals include correct fbcon text rendering, 1-bpp foreground/background expansion, color image copies, clipping at all edges, and correct low-bpp behavior with reversed pixels and unaligned destinations.
