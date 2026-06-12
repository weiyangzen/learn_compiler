# Research: sources/linux/drivers/video/fbdev/c2p_core.h

## Purpose
`c2p_core.h` contains the shared bit-transpose primitives used by the chunky-to-planar conversion implementations. It is optimized for compile-time-known transpose widths and assumes big-endian word interpretation.

## Important APIs/Data Structures
The core helpers are `_transp()` for one masked transpose step, `get_mask()` for standard bit masks, `transp8()` for transpose operations across eight 32-bit words, `transp4()` and `transp4x()` for four-word variants, and `comp()` for masked composition of new and existing destination words.

## Control Flow
Conversion functions feed arrays of 32-bit words through a fixed sequence of `transp*()` calls. Each transpose helper switches on compile-time-sized block parameters and calls `_transp()` for the affected word pairs. Unsupported sizes intentionally trigger `BUILD_BUG()`.

## Dependencies
The header includes `<linux/build_bug.h>` and expects `u32` to be defined by the including source. It depends on the implementation files to include Linux integer types and to call it with valid constants.

## Integration Points
`c2p_planar.c` uses `transp8()` for 32-pixel blocks, while `c2p_iplan2.c` uses `transp4()`/`transp4x()` for 16-pixel blocks. `comp()` is used by both implementations for masked partial-word writes.

## Risks
The file documents a big-endian assumption; using it unchanged on layouts with different byte significance can produce bit-plane reversals. Because `BUILD_BUG()` catches only unsupported constant cases, runtime misuse through unexpected dimensions must be prevented in callers. The functions are inline and performance-sensitive, so refactoring can affect code generation.

## Test/Build Signals
Build failures from `BUILD_BUG()` indicate invalid transpose parameters. Runtime validation should use known chunky bit patterns and inspect resulting bit planes for each supported block sequence, especially leading/trailing masks and endian-sensitive byte order.
