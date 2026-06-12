# Research: sources/linux/arch/sparc/lib/clear_page.S

## Purpose
VIS-based SPARC64 page clear routine, including the aliasing-aware `clear_user_page` path that installs a temporary TLB mapping.

## Important APIs/Data Structures
- Public entry points: `_clear_page`, `clear_user_page`, `clear_page_common`
- Key constants/data: `PAGE_SIZE`, thread-info preemption fields, and SPARC DTLB/ASI constants where applicable.

## Control Flow
The exported `_clear_page` jumps into a common body. `clear_user_page` first computes a temporary TLB mapping from the virtual alias bits, bumps the preemption counter, programs the DTLB entry, and then enters VIS mode. `clear_page_common` zeroes the page in 64-byte VIS block stores, executes a sync barrier, exits VIS mode, demaps the temporary TLB entry when necessary, and restores the preemption count.

## Dependencies
Dependencies are `linux/export.h`, `linux/pgtable.h`, `asm/visasm.h`, `asm/thread_info.h`, `asm/page.h`, `asm/spitfire.h`, `asm/head.h`; these files also rely on VIS save/restore macros, page geometry, and architecture-specific MMU constants. Build-visible context: `lib-$(CONFIG_SPARC64) += copy_page.o clear_page.o bzero.o`; `lib-$(CONFIG_SPARC64) +=  NG4patch.o NG4copy_page.o NG4clear_page.o NG4memset.o`

## Integration Points
These routines are the backing implementations for high-frequency page copy/clear operations used by the VM subsystem. Some are directly exported, while others are selected by runtime patching from neighboring patch files.

## Risks
The fast paths mix MMU state, preemption accounting, VIS state, and cache/store barriers. Any sequencing bug can corrupt unrelated memory or leave stale temporary mappings behind.

## Test/Build Signals
The source is 107 lines long and exposes 2 locally visible symbol(s). Observable implementation traits in the file are ASI-aware memory access, VIS/FPU-assisted paths, explicit memory barriers. Successful assembly or compilation also depends on the include/macro contract staying consistent with neighboring SPARC library files.
