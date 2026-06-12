# Research: sources/linux/arch/sparc/lib/NG4copy_page.S

## Purpose
Niagara-4 optimized page-copy routine tuned for strong prefetch and cache-initializing stores.

## Important APIs/Data Structures
- Public entry points: `NG4copy_user_page`
- Key constants/data: `PAGE_SIZE`, thread-info preemption fields, and SPARC DTLB/ASI constants where applicable.

## Control Flow
The function prefetches several source cache lines up front, then loops over 64-byte chunks: load eight 64-bit words from the source and emit `ASI_ST_BLKINIT_MRU_P` stores into the destination. The loop ends with a `membar` before returning.

## Dependencies
Dependencies are `asm/asi.h`, `asm/page.h`; these files also rely on VIS save/restore macros, page geometry, and architecture-specific MMU constants. Build-visible context: `lib-$(CONFIG_SPARC64) +=  NG4patch.o NG4copy_page.o NG4clear_page.o NG4memset.o`

## Integration Points
These routines are the backing implementations for high-frequency page copy/clear operations used by the VM subsystem. Some are directly exported, while others are selected by runtime patching from neighboring patch files.

## Risks
The fast paths mix MMU state, preemption accounting, VIS state, and cache/store barriers. Any sequencing bug can corrupt unrelated memory or leave stale temporary mappings behind.

## Test/Build Signals
The source is 58 lines long and exposes 1 locally visible symbol(s). Observable implementation traits in the file are ASI-aware memory access, prefetching, explicit memory barriers. Successful assembly or compilation also depends on the include/macro contract staying consistent with neighboring SPARC library files.
