# Research: sources/linux/arch/sparc/lib/NG4clear_page.S

## Purpose
Niagara-4 optimized page-clear routine that zeroes an entire page with block-initializing stores instead of scalar stores.

## Important APIs/Data Structures
- Public entry points: `NG4clear_page`, `NG4clear_user_page`
- Key constants/data: `PAGE_SIZE`, thread-info preemption fields, and SPARC DTLB/ASI constants where applicable.

## Control Flow
The routine sets `PAGE_SIZE`, repeatedly emits two `stxa` block-init stores per 64-byte chunk, advances by `0x40`, and ends with a store-ordering `membar`. The `clear_page` and `clear_user_page` entry points share the same body.

## Dependencies
Dependencies are `asm/asi.h`, `asm/page.h`; these files also rely on VIS save/restore macros, page geometry, and architecture-specific MMU constants. Build-visible context: `lib-$(CONFIG_SPARC64) +=  NG4patch.o NG4copy_page.o NG4clear_page.o NG4memset.o`

## Integration Points
These routines are the backing implementations for high-frequency page copy/clear operations used by the VM subsystem. Some are directly exported, while others are selected by runtime patching from neighboring patch files.

## Risks
The fast paths mix MMU state, preemption accounting, VIS state, and cache/store barriers. Any sequencing bug can corrupt unrelated memory or leave stale temporary mappings behind.

## Test/Build Signals
The source is 30 lines long and exposes 2 locally visible symbol(s). Observable implementation traits in the file are ASI-aware memory access, explicit memory barriers. Successful assembly or compilation also depends on the include/macro contract staying consistent with neighboring SPARC library files.
