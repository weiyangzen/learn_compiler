# Research: sources/linux/drivers/video/fbdev/core/fb_copyarea.h

## Purpose
This header implements the shared packed-pixel area-copy algorithm used by framebuffer copy helpers. It handles clipping, overlap direction, bit alignment, pixel-order reversal, and word-at-a-time reads/writes through the selected memory backend.

## Important APIs and Data Structures
The top-level inline API is `fb_copyarea(struct fb_info *p, const struct fb_copyarea *area)`. Lower helpers include `fb_copy_aligned_fwd()`, `fb_copy_aligned_rev()`, `fb_copy_fwd()`, `fb_copy_rev()`, `fb_copy_offset()`, and `fb_copy_offset_masked()`. It uses `struct fb_address`, `struct fb_reverse`, and `struct fb_copyarea`.

## Control Flow
`fb_copyarea()` clips the requested rectangle to virtual resolution, initializes source and destination bit addresses, decides whether reverse copying is required for overlapping regions, then copies each scanline with aligned or unaligned paths. Edge masks preserve unaffected bits at partial-word boundaries.

## Dependencies
The header depends on address read/write functions supplied by the including backend (`cfbmem.h` for I/O memory), bit manipulation helpers from `fb_draw.h`, framebuffer geometry in `fb_info`, and optional pixel reversal.

## Integration Points
`cfbcopyarea.c` includes this header for I/O-memory framebuffers. Equivalent system-memory helpers can include the same algorithm with different address accessors.

## Risks
The implementation is sensitive to off-by-one errors in bit offsets, word masks, and reverse-copy overlap handling. Low-bpp packed formats and nonzero `xoffset`/`yoffset` expand the test surface. Since it is header-only, every backend gets the same logic but with backend-specific memory semantics.

## Test and Build Signals
Build signals are successful compilation of cfb copy helpers. Runtime signals include correct scrolling for overlapping source/destination rectangles in all directions, clipping against virtual bounds, unchanged pixels outside partial-word edges, and correct behavior for 1/2/4/8/16/32 bpp framebuffers.
