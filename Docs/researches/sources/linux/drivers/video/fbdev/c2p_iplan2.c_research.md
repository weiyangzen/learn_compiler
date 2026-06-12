# Research: sources/linux/drivers/video/fbdev/c2p_iplan2.c

## Purpose
`c2p_iplan2.c` implements conversion from 8-bit chunky pixels to interleaved planar framebuffer memory with two bytes of interleave. It exports `c2p_iplan2()` as a GPL symbol for framebuffer drivers.

## Important APIs/Data Structures
The main public API is `c2p_iplan2(void *dst, const void *src, u32 dx, u32 dy, u32 width, u32 height, u32 dst_nextline, u32 src_nextline, u32 bpp)`. Internally it uses a union of 16 bytes/four words, `c2p_16x8()` for the transpose sequence, `perm_c2p_16x8[]` for output order, and store helpers for full and masked blocks.

## Control Flow
The function computes the initial destination byte position from `dy`, `dx`, and `bpp`, then processes each scanline. If a line fits within one 16-pixel block, it zero-fills a temporary block, copies source bytes at the destination bit offset, transposes, and masked-writes the partial destination. Longer lines handle a leading masked block, any number of full 16-pixel blocks, and a trailing masked block.

## Dependencies
The implementation depends on `<linux/export.h>`, `<linux/module.h>`, `<linux/string.h>`, `<linux/unaligned.h>`, `c2p.h`, and `c2p_core.h`. It uses big-endian unaligned word accessors and the core transpose/masked-compose helpers.

## Integration Points
Drivers that need 2-byte interleaved planar output call the exported `c2p_iplan2()` symbol. It is integrated as a data conversion routine and does not manage framebuffer registration or hardware access.

## Risks
The documented supported bpp values are 2, 4, or 8; other values would alter loop counts and destination stepping in undefined ways. The implementation assumes source buffers contain enough bytes for each requested line and destination memory is writable for every touched plane/interleave word. Mask computation for single-block writes mutates `first` with `first &= last`, so the one-block path is isolated but should not be rearranged casually.

## Test/Build Signals
Build should export `c2p_iplan2` with GPL visibility. Runtime tests should cover `dx` aligned and unaligned to 16 pixels, widths below/equal/above 16, multiple lines, bpp 2/4/8, and preservation of untouched destination bits in masked writes.
