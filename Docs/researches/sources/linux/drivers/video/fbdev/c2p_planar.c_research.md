# Research: sources/linux/drivers/video/fbdev/c2p_planar.c

## Purpose
`c2p_planar.c` implements conversion from 8-bit chunky source pixels to a traditional planar framebuffer. It exports `c2p_planar()` as a GPL symbol for fbdev users that need software conversion into bit planes.

## Important APIs/Data Structures
The public function is `c2p_planar(void *dst, const void *src, u32 dx, u32 dy, u32 width, u32 height, u32 dst_nextline, u32 dst_nextplane, u32 src_nextline, u32 bpp)`. Internally it uses a 32-byte/eight-word union, `c2p_32x8()` for transpose operations, `perm_c2p_32x8[]` for output order, and `store_planar()`/`store_planar_masked()` for destination writes.

## Control Flow
Each scanline is split into a possible leading masked 32-pixel block, full 32-pixel blocks, and a trailing masked block. Source chunky bytes are copied into the temporary union, converted through a fixed transpose sequence, and written one plane at a time, with `dst_nextplane` spacing between planes. Masked writes preserve existing destination bits outside the requested pixel range.

## Dependencies
The file depends on Linux export/module/string helpers, unaligned big-endian accessors, and the shared C2P declarations/core helpers. It relies on `get_unaligned_be32()` and `put_unaligned_be32()` because destination pointers may not be naturally aligned.

## Integration Points
Framebuffer drivers call the exported `c2p_planar()` routine when rendering chunky image data into planar memory. The function sits below fbdev drawing paths and above raw memory writes; it does not know about specific hardware registers.

## Risks
The documented bpp range is 1 through 8. Invalid `bpp`, stride, width, or buffer sizes can cause out-of-bounds reads/writes because the routine trusts callers. Endian assumptions are inherited from `c2p_core.h`. Partial-block masking is subtle and must preserve destination content outside the affected pixels.

## Test/Build Signals
Build should provide the `c2p_planar` GPL export and module metadata. Runtime tests should compare generated planes for bpp 1 through 8, aligned and unaligned `dx`, widths around 32-pixel boundaries, multi-line strides, and prefilled destination buffers to verify mask preservation.
