# Research: sources/linux/drivers/video/fbdev/atafb_mfb.c

## Purpose

`atafb_mfb.c` provides low-level monochrome framebuffer operations for the Atari framebuffer driver. It handles 1 bpp packed-pixel modes used by ST high, TT high, Falcon mono, and other monochrome paths.

## Important APIs and Data Structures

- `atafb_mfb_copyarea()` copies monochrome rectangular areas using byte-oriented `fb_memmove()`.
- `atafb_mfb_fillrect()` fills monochrome regions with either zero bytes or `0xff` bytes via Atari-optimized memory helpers.
- `atafb_mfb_linefill()` writes 1-bit source glyph data directly to the destination.
- The only persistent data structure is `struct fb_info`; all geometry comes from parameters supplied by `atafb.c`.

## Control Flow

`atafb_mfb_copyarea()` has a whole-screen fast path when both `sx` and `dx` are zero and the pixel `width` equals `next_line`, then otherwise copies row-by-row. It chooses top-down or bottom-up row order based on `dy <= sy` to handle overlapping copies.

`atafb_mfb_fillrect()` computes the byte destination from `sy`, `sx`, and `next_line`. It uses a contiguous fill path for full-line fills and row-by-row fills otherwise. Nonzero colors call `fb_memset255()`, while zero colors call `fb_memclear()` or `fb_memclear_small()`.

`atafb_mfb_linefill()` copies each source glyph byte into the framebuffer for `width / 8` bytes. It does not use foreground/background colors, because in 1 bpp mode the source byte is already the desired bit pattern under the caller's monochrome convention.

## Dependencies

The file includes `<linux/string.h>`, `<linux/fb.h>`, `atafb.h`, and `atafb_utils.h`. It depends on m68k-optimized memory helpers from `atafb_utils.h` and on the caller providing byte-aligned monochrome operations.

## Integration Points

- `atafb.c` calls these functions when `info->var.bits_per_pixel == 1`.
- It is the fallback for monochrome console acceleration in the Atari fbdev path.
- The behavior must match the visual convention chosen by hardware-specific fix/var encoding, such as `FB_VISUAL_MONO01` or `FB_VISUAL_MONO10`.

## Risks

- The code shifts coordinates by three and writes whole bytes; partial-byte rectangle widths or x positions are not handled inside this file.
- `atafb_mfb_linefill()` ignores `bgcolor` and `fgcolor`, which is correct only if the caller/source data has already encoded the desired monochrome bits.
- Like the planar blitters, there are no internal bounds checks.

## Test and Build Signals

- Build signal is successful linkage with `atafb.c` and `atafb_utils.h`.
- Runtime signals include correct monochrome fbcon scrolling, full-screen clears, rectangle fills, overlapping copy operations, and glyph rendering in both normal and inverted colormap modes.
