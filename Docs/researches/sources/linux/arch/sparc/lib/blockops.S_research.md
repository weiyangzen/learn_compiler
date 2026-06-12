# Research: sources/linux/arch/sparc/lib/blockops.S

## Purpose
Page-sized block zero/copy helpers optimized for the common `PAGE_SIZE` and `2 * PAGE_SIZE` cases.

## Important APIs/Data Structures
- Exported entry points: `bzero_1page` and `__copy_1page`.
- Macro kernels: `BLAST_BLOCK` zeroes 64 bytes, and `MIRROR_BLOCK` copies 32 bytes with paired loads/stores.

## Control Flow
Both routines simply iterate over a page in coarse-grained blocks. `bzero_1page` emits four 64-byte zero blocks per loop trip; `__copy_1page` emits eight 32-byte mirrored copy blocks per loop trip.

## Dependencies
Dependencies are `linux/export.h`, `linux/linkage.h`, `asm/page.h`. Build-visible context: `lib-$(CONFIG_SPARC32) += blockops.o`

## Integration Points
These are specialized fast paths for page-sized operations on SPARC32, kept separate from the more complex SPARC64 page copy/clear code.

## Risks
The code is straightforward, but the note in the source ties instruction count to other low-level assembly (`arch/sparc/mm/hypersparc.S`), so even cosmetic changes can break hidden dependencies.

## Test/Build Signals
The source is 93 lines long and exposes 2 locally visible symbol(s). Observable implementation traits in the file are mostly straight-line integer/memory operations. Successful assembly or compilation also depends on the include/macro contract staying consistent with neighboring SPARC library files.
