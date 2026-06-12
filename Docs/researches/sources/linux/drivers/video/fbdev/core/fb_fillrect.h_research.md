# Research: sources/linux/drivers/video/fbdev/core/fb_fillrect.h

## Purpose
This header implements the shared packed-pixel rectangle fill and invert algorithm. It turns fbdev fill requests into word-at-a-time masked writes for arbitrary bpp and alignment.

## Important APIs and Data Structures
The top-level inline API is `fb_fillrect(struct fb_info *p, const struct fb_fillrect *rect)`. Supporting types and helpers include `struct fb_pattern`, `pixel_to_pat()`, `bitfill()`, `bitinvert()`, `fb_fillrect_static()`, `fb_rotate()`, and `fb_fillrect_rotating()`.

## Control Flow
`fb_fillrect()` clips the rectangle to virtual resolution, initializes the destination bit address, derives a repeated pixel pattern from the selected color, and chooses a static or rotating fill path depending on bpp/alignment. `ROP_COPY` writes the pattern, while other supported operation flow inverts selected bits.

## Dependencies
It depends on `fb_draw.h`, backend address accessors, framebuffer geometry and bpp in `fb_info`, `struct fb_fillrect`, ROP constants, endian behavior, and optional pixel-order reversal.

## Integration Points
`cfbfillrect.c` includes this header for I/O-memory framebuffers, and system-memory helpers can reuse the same algorithm with alternate accessors. fbcon clear and margin operations commonly exercise this path.

## Risks
Pattern generation must match bpp and endian ordering, especially for 1/2/4 bpp formats. Edge masks must preserve pixels outside the rectangle. Very small or fully clipped rectangles should exit cleanly without underflow.

## Test and Build Signals
Build signals are cfb/sys fill helper compilation. Runtime signals include correct fills at each supported bpp, proper clipping, correct invert behavior, stable operation on unaligned x coordinates, and no writes outside the requested rectangle.
