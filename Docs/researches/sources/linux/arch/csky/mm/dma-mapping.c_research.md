# Research: sources/linux/arch/csky/mm/dma-mapping.c

## Purpose
This implementation file provides the dma-mapping.c architecture-specific runtime logic for sources/linux/arch/csky/mm. The visible entry points center on `cache_op`, `dma_wbinv_set_zero_range`, `arch_dma_prep_coherent`, `arch_sync_dma_for_device`, and `arch_sync_dma_for_cpu` and the file uses local macros such as architecture encodings to translate Linux core hooks into target-specific behavior.

## Important APIs/Data Structures
Primary callable surface: `cache_op`, `dma_wbinv_set_zero_range`, `arch_dma_prep_coherent`, `arch_sync_dma_for_device`, and `arch_sync_dma_for_cpu`. Important types or declarations: `struct page`, and `enum dma_data_direction`. Direct dependencies exposed in the file include `linux/cache.h`, `linux/dma-map-ops.h`, `linux/genalloc.h`, `linux/highmem.h`, `linux/io.h`, `linux/mm.h`, `linux/scatterlist.h`, `linux/types.h`, and `asm/cache.h`.

## Control Flow
Control flow is organized around helper-to-entry-point progression: file-local logic prepares architecture state, then externally reachable routines such as `cache_op`, `dma_wbinv_set_zero_range`, `arch_dma_prep_coherent`, `arch_sync_dma_for_device`, and `arch_sync_dma_for_cpu` validate inputs, invoke lower-level kernel primitives, and finish by updating CPU, tracing, or MM-visible state.

## Dependencies
Header-level dependencies: `linux/cache.h`, `linux/dma-map-ops.h`, `linux/genalloc.h`, `linux/highmem.h`, `linux/io.h`, `linux/mm.h`, `linux/scatterlist.h`, `linux/types.h`, and `asm/cache.h`.

## Integration Points
`sources/linux/arch/csky/mm/dma-mapping.c` integrates upward with generic kernel subsystems through exported routines such as `cache_op`, `dma_wbinv_set_zero_range`, `arch_dma_prep_coherent`, `arch_sync_dma_for_device`, and `arch_sync_dma_for_cpu` and downward with architecture support from `linux/cache.h`, `linux/dma-map-ops.h`, `linux/genalloc.h`, `linux/highmem.h`, `linux/io.h`, and `linux/mm.h`. It is typically selected when the `sources/linux/arch/csky/mm` subtree is enabled.

## Risks
Architecture code is sensitive to ABI, register, cache, and memory-ordering assumptions; small logic changes can fail only on real hardware or SMP paths.

## Test/Build Signals
Build health is signaled first by successful architecture compilation with the relevant config options enabled. Runtime confidence comes from subsystem-specific kernel selftests, boot smoke tests, and architecture exercisers for the touched area.
