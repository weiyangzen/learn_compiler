# Research: sources/linux/drivers/video/fbdev/atafb_utils.h

## Purpose

`atafb_utils.h` contains performance-critical helper routines for Atari framebuffer software drawing. It provides m68k inline-assembly memory clear/set/move routines and, when included with `BPL` defined, planar color-expansion and column movement helpers for interleaved Atari bitplanes.

## Important APIs and Data Structures

- `fb_memclear_small()`, `fb_memclear()`, `fb_memset255()`, `fb_memmove()`, and `fast_memmove()` are optimized byte/word/longword memory operations for framebuffer blits.
- `four2long[]` expands 4-bit nibbles into byte-repeated masks used by 8-pixel planar helpers.
- `expand8_col2mask()`, `expand8_2col2mask()`, `fill8_col()`, and `fill8_2col()` handle 8-pixel partial columns.
- `two2word[]`, `expand16_col2mask()`, `expand16_2col2mask()`, and `fill16_col()` support 16-pixel groups.
- `memmove32_col()` copies masked 32-bit column data across rows while preserving neighboring column bits.

## Control Flow

The memory helpers branch on size, alignment, and copy direction to choose small inline instruction sequences or larger unrolled loops. `fb_memmove()` explicitly handles forward and reverse overlapping moves. `fast_memmove()` assumes a size divisible by 16 and copies longword groups with `movem`.

The planar helpers are active only under `#ifdef BPL`. Color expansion converts a packed color index or foreground/background pair into per-plane longword masks. Fill helpers then write those masks into destination addresses in the interleaved format. `memmove32_col()` reads source and destination longwords, combines them through a mask, and advances by a signed row stride.

## Dependencies

This header is m68k-specific because it uses Motorola 68k inline assembly, registers such as `d4`, `d5`, `d6`, and instructions such as `movem.l` and `dbra`. It depends on kernel integer types (`u8`, `u32`, `size_t`) supplied by including C files. The planar section depends on a compile-time `BPL` macro supplied by `atafb_iplan2p2.c`, `atafb_iplan2p4.c`, or `atafb_iplan2p8.c`.

## Integration Points

- Included by `atafb_mfb.c` for memory helpers.
- Included by all `atafb_iplan2p*.c` files after defining `BPL`.
- Indirectly supports `atafb.c` drawing callbacks by providing the primitive memory and mask operations used by its depth-specific blitters.

## Risks

- Inline assembly constrains architecture portability and is sensitive to compiler register constraints.
- Several routines return `0` rather than the destination pointer expected by standard `memset`/`memmove`, so they are not exact drop-in replacements for callers that use return values.
- `fast_memmove()` assumes the size is divisible by 16; misuse can skip tail bytes.
- Planar helpers depend on `BPL` being one of the expected values and on callers using correct Atari layout alignment.

## Test and Build Signals

- Build signal requires an m68k toolchain/configuration that accepts the inline assembly constraints.
- Runtime signals are visual correctness and performance of clears, scrolls, overlapping moves, partial-column fills, and glyph rendering across 1/2/4/8 bpp Atari modes.
