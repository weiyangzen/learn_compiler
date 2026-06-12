# Research: sources/linux/arch/x86/include/asm/highmem.h

## Purpose
Defines x86 highmem and local-kmap support macros, including PKMAP numbering helpers and architecture hooks that synchronize temporary mappings with TLB state.

## Important APIs/Data Structures
- Important macros/constants: `_ASM_X86_HIGHMEM_H`, `LAST_PKMAP_MASK`, `PKMAP_NR`, `PKMAP_ADDR`, `flush_cache_kmaps`, `arch_kmap_local_post_map`, `arch_kmap_local_post_unmap`

## Control Flow
The header contributes address arithmetic for PKMAP slots and post-map/post-unmap hooks that update or flush local mapping state when generic highmem code installs temporary PTEs.

## Dependencies
- Direct includes: `<linux/interrupt.h>`, `<linux/threads.h>`, `<asm/tlbflush.h>`, `<asm/fixmap.h>`, `<asm/pgtable_areas.h>`.
- Build signal from the file itself: approximately 73 lines of declarations/macros, which indicates this header is mostly declarative.

## Integration Points
Supports generic highmem and `kmap_local_*` code on x86 by tying temporary mappings to fixmap slots and local TLB flush helpers.

## Risks
Temporary mapping bugs are easy to miss under low-memory tests and show up under highmem stress, interrupt nesting, or preemption-sensitive kmap-local usage.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
