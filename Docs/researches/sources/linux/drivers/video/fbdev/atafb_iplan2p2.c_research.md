# Research: sources/linux/drivers/video/fbdev/atafb_iplan2p2.c

## Purpose

`atafb_iplan2p2.c` implements low-level drawing primitives for Atari interleaved planar framebuffer modes with 2 bitplanes and 2-byte interleave. It backs `atafb.c` operations when the active mode is 2 bits per pixel.

## Important APIs and Data Structures

- `BPL` is set to `2` before including `atafb_utils.h`, specializing shared planar helpers for two planes.
- `atafb_iplan2p2_copyarea()` moves rectangular pixel regions inside the framebuffer.
- `atafb_iplan2p2_fillrect()` fills a clipped rectangle with a 2-bit color index.
- `atafb_iplan2p2_linefill()` expands 1-bit glyph data into foreground/background 2-plane pixels for one scanline.
- The implementation uses `u8 *` and `u32 *` views over `info->screen_base`, plus masks produced by `expand8_col2mask()`, `expand16_col2mask()`, and `expand16_2col2mask()`.

## Control Flow

Copying first determines direction with `upwards = (dy < sy) || (dy == sy && dx < sx)` so overlapping regions are copied safely. If source and destination have matching 16-pixel parity, the function handles partial leading/trailing 8-pixel columns with `memmove32_col()` and copies the aligned middle with direct 32-bit loops. If parity differs, it rebuilds destination longwords with masks and shift operations so the two interleaved plane bytes land in the correct columns.

Rectangle fill computes the first destination longword from `sy`, `sx`, and `next_line`. It optionally fills a leading 8-pixel partial column, fills full 16-pixel groups through `fill16_col()`, then handles a trailing partial column. Line fill follows the same split: optional leading 8 pixels, a 16-pixel loop that consumes `u16` glyph masks, and an optional tail.

## Dependencies

The file depends on `<linux/fb.h>`, `<linux/string.h>`, `<asm/setup.h>`, `atafb.h`, and the `BPL`-specialized helpers from `atafb_utils.h`. It expects `info->screen_base` to point at Atari interleaved-planar memory and `next_line` to be the byte stride for the active virtual framebuffer.

## Integration Points

- Called only by `atafb.c` for 2 bpp `fillrect`, `copyarea`, and 1-bit `imageblit` paths.
- Shares most algorithms with the 4-plane and 8-plane implementations; the main difference is the number of longwords handled per 16-pixel group.
- Relies on the core driver to clip destination and source rectangles before entry.

## Risks

- The copy logic is sensitive to 16-pixel alignment and left/right 8-pixel partial columns; wrong caller clipping or unaligned dimensions can expose edge corruption.
- Pointer arithmetic mixes bytes, longwords, and `BPL` scaling, making maintenance error-prone.
- The pathological odd-to-even and even-to-odd copy paths preserve partial destination data by reading existing framebuffer words; bugs there can overwrite neighboring pixels.
- There are no explicit bounds checks in this file.

## Test and Build Signals

- Build signal is successful compilation with m68k-compatible inline helpers from `atafb_utils.h`.
- Runtime tests should cover 2 bpp fbcon text, `copyarea` with overlapping up/down and left/right moves, rectangles starting on both 0 and 8 modulo 16 pixel boundaries, and glyph rendering with odd widths.
