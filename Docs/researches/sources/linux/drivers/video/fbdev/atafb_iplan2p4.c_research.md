# Research: sources/linux/drivers/video/fbdev/atafb_iplan2p4.c

## Purpose

`atafb_iplan2p4.c` implements low-level framebuffer drawing for Atari 4-plane interleaved planar modes. It is the 4 bits-per-pixel counterpart to the 2-plane and 8-plane Atari blitter files.

## Important APIs and Data Structures

- `BPL` is set to `4`, causing `atafb_utils.h` to generate helper behavior for four planes.
- `atafb_iplan2p4_copyarea()` copies rectangular areas while preserving overlapping semantics.
- `atafb_iplan2p4_fillrect()` expands a 4-bit color across the four interleaved bitplanes.
- `atafb_iplan2p4_linefill()` expands monochrome image/glyph masks into foreground/background 4-plane pixels.
- Temporary arrays such as `pval[4]`, `fgm[4]`, and `bgm[4]` hold plane masks, though this file actively uses two 32-bit words per full 16-pixel group.

## Control Flow

Copy control flow mirrors the 2-plane implementation. Matching source/destination 16-pixel parity uses special column movement for leading/trailing halves and direct longword copying for full middle groups. Mismatched parity shifts masked bytes between longwords to rebuild interleaved plane order. Reverse copies start from the bottom/right edge to avoid clobbering source data.

Fill control flow splits the rectangle into a leading 8-pixel partial column, full 16-pixel chunks, and a trailing partial column. The full chunk loop writes two longwords per 16 pixels because four bitplanes at two-byte interleave occupy two 32-bit stores. Line fill similarly consumes `u16` source masks and writes two expanded longwords per 16-pixel glyph segment.

## Dependencies

The file includes `<linux/string.h>`, `<linux/fb.h>`, `<asm/setup.h>`, `atafb.h`, and `atafb_utils.h`. It depends on helper routines/macros such as `memmove32_col()`, `expand8_col2mask()`, `expand16_col2mask()`, `fill8_col()`, `fill16_col()`, and `fill8_2col()`.

## Integration Points

- `atafb.c` calls these functions when `info->var.bits_per_pixel == 4`.
- The code assumes the core driver has already clipped rectangles and validated source bounds.
- It shares the same planar helper contract as the 2-plane and 8-plane files, so helper changes affect all three implementations.

## Risks

- Full-width and partial-width paths use different pointer increments and masks; a small arithmetic change can affect only edge columns and be hard to spot.
- Overlap handling depends on correctly identifying copy direction and matching 16-pixel parity.
- The implementation is format-specific and cannot be reused for packed-pixel 4 bpp modes.
- No internal bounds checks are present, so invalid coordinates can write outside the mapped framebuffer.

## Test and Build Signals

- Build signal is successful compilation with `BPL=4` specialization.
- Runtime signals include correct 16-color fbcon output, solid fills at all color indices, glyph rendering with nonzero background colors, and copy tests across aligned, leading-half, trailing-half, and parity-mismatched positions.
