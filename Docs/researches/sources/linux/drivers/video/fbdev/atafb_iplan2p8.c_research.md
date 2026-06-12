# Research: sources/linux/drivers/video/fbdev/atafb_iplan2p8.c

## Purpose

`atafb_iplan2p8.c` implements low-level framebuffer operations for Atari 8-plane interleaved planar modes, supporting 8 bits per pixel in the Atari framebuffer driver.

## Important APIs and Data Structures

- `BPL` is set to `8`, specializing the shared Atari blit helpers for eight bitplanes.
- `atafb_iplan2p8_copyarea()` performs overlap-safe rectangular copies.
- `atafb_iplan2p8_fillrect()` fills rectangles with an 8-bit palette index expanded across eight bitplanes.
- `atafb_iplan2p8_linefill()` renders one scanline of 1-bit source data into foreground/background 8-plane pixels.
- The core temporary structures are longword masks and `pval[4]`, where all four entries are used for the four longwords that represent a 16-pixel, 8-plane segment.

## Control Flow

The copy routine first branches on whether source and destination start in the same 16-pixel half. Matching parity allows direct longword copying of aligned middle chunks, with `memmove32_col()` used for leading or trailing 8-pixel columns. Mismatched parity uses shift-and-mask loops to reorder bytes between neighboring longwords. Both forward and reverse loops exist to handle overlapping source/destination regions correctly.

The fill routine calculates the destination from `screen_base`, row, and 16-pixel-aligned column. It handles a leading half-column if `sx & 15`, writes full 16-pixel rows through `fill16_col()`, and handles any remaining half-column. The line-fill path consumes source glyph bytes/words, expands foreground/background color masks, and writes four longwords per full 16-pixel segment.

## Dependencies

This file depends on fbdev types, m68k setup declarations, `atafb.h`, and `atafb_utils.h`. It also depends on the Atari framebuffer layout: 8 planes interleaved in 2-byte chunks, 16-pixel groups as the natural full unit, and `next_line` as the byte stride.

## Integration Points

- `atafb.c` dispatches to this file for 8 bpp software drawing.
- It is format-compatible with Atari TT low or Falcon 8-plane modes selected by the core driver.
- It uses the same helper layer as the 2-plane and 4-plane files, but exercises the widest mask arrays and largest per-pixel memory footprint among them.

## Risks

- This file has the largest copy/fill surface among the planar blitters, so pointer and mask errors can corrupt up to four longwords per 16-pixel chunk.
- Mismatched parity copy paths must preserve existing destination half-columns while shifting all eight planes; edge cases are especially fragile.
- It assumes pre-clipped rectangles and valid source data from `atafb.c`.
- Performance depends on direct longword loops and specialized helpers; generic replacements may regress fbcon responsiveness on old hardware.

## Test and Build Signals

- Build signal is successful compilation with `BPL=8`.
- Runtime tests should validate 256-color fills, glyph drawing with varied foreground/background palette indices, and copy operations for aligned, half-column, overlapping, and odd/even parity cases.
