# Research: sources/linux/drivers/video/fbdev/c2p.h

## Purpose
`c2p.h` is the public declaration header for chunky-to-planar framebuffer conversion helpers. It exposes conversion functions used by planar framebuffer drivers without exposing the transpose implementation details.

## Important APIs/Data Structures
The header declares `c2p_planar()` for conventional planar framebuffers and `c2p_iplan2()` for two-byte interleaved planar layouts. Both APIs take destination/source pointers, destination pixel offsets, width/height, line strides, and bits-per-pixel parameters. `c2p_planar()` also takes a destination plane stride.

## Control Flow
There is no executable control flow in this header. Callers include it to invoke conversion routines implemented in `c2p_planar.c` and `c2p_iplan2.c`.

## Dependencies
The header includes `<linux/types.h>` for `u32`. It is coupled to the exported GPL symbols from the C2P implementation files.

## Integration Points
Planar fbdev drivers or rendering helpers can call these functions when they receive 8-bit chunky source image data that must be written to planar hardware memory. The API integrates at the software drawing/data-conversion boundary rather than at driver probe time.

## Risks
The prototypes do not encode valid ranges for `bpp`, strides, or dimensions; callers must pass values compatible with the selected implementation. The underlying core assumes big-endian word ordering, which affects portability.

## Test/Build Signals
Build validation requires both implementation objects when callers reference the symbols. Runtime tests should compare converted planar memory against known patterns for aligned and unaligned `dx`, partial-width writes, multiple heights, and supported bpp values.
