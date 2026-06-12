# Research: sources/linux/arch/sparc/lib/copy_page.S

## Purpose
VIS-based SPARC64 page copy routine with a temporary TLB mapping path and a runtime-tunable fast path for UltraSPARC-III era systems.

## Important APIs/Data Structures
- Public entry points: `copy_user_page`, `cheetah_patch_copy_page`, `cheetah_copy_page_insn`
- Key constants/data: `PAGE_SIZE`, thread-info preemption fields, and SPARC DTLB/ASI constants where applicable.

## Control Flow
The function builds temporary DTLB mappings for both destination and source, disables preemption, and then enters one of two VIS-heavy copy loops. The branch at `cheetah_copy_page_insn` is deliberately patchable: `cheetah_patch_copy_page` can NOP it out to fall through to the alternate fast path. Both paths finish by demapping the temporary translations and restoring the preemption counter.

## Dependencies
Dependencies are `linux/export.h`, `asm/visasm.h`, `asm/thread_info.h`, `asm/page.h`, `linux/pgtable.h`, `asm/spitfire.h`, `asm/head.h`; these files also rely on VIS save/restore macros, page geometry, and architecture-specific MMU constants. Build-visible context: `lib-$(CONFIG_SPARC64) += copy_page.o clear_page.o bzero.o`; `lib-$(CONFIG_SPARC64) +=  NG4patch.o NG4copy_page.o NG4clear_page.o NG4memset.o`

## Integration Points
These routines are the backing implementations for high-frequency page copy/clear operations used by the VM subsystem. Some are directly exported, while others are selected by runtime patching from neighboring patch files.

## Risks
The fast paths mix MMU state, preemption accounting, VIS state, and cache/store barriers. Any sequencing bug can corrupt unrelated memory or leave stale temporary mappings behind.

## Test/Build Signals
The source is 253 lines long and exposes 1 locally visible symbol(s). Observable implementation traits in the file are ASI-aware memory access, VIS/FPU-assisted paths, prefetching, explicit memory barriers. Successful assembly or compilation also depends on the include/macro contract staying consistent with neighboring SPARC library files.
