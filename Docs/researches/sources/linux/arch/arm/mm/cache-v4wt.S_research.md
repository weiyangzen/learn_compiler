# Research: sources/linux/arch/arm/mm/cache-v4wt.S
## Purpose
This file implements write-through ARMv4 cache maintenance. It provides whole-cache and line-based invalidation/coherency helpers tuned for a write-through D-cache without a write buffer.

## Important APIs/Data Structures
- Exported symbols: `v4wt_flush_icache_all`, `v4wt_flush_kern_cache_all`, `v4wt_flush_user_cache_range`, `v4wt_coherent_{kern,user}_range`, `v4wt_flush_kern_dcache_area`, `v4wt_dma_{flush,map,unmap}_area`.
- Internal helper: `v4wt_dma_inv_range`.
- Geometry constants: `CACHE_DLINESIZE`, `CACHE_DSEGMENTS`, `CACHE_DENTRIES`, `CACHE_DLIMIT`.

## Control Flow
Whole-cache operations invalidate I-cache and D-cache directly. Range operations compare the size against `CACHE_DLIMIT`; large ranges flush the whole cache, while smaller ranges iterate over data lines and optionally instruction lines when `VM_EXEC` is set. DMA map is a no-op, DMA unmap invalidates unless the transfer was `DMA_TO_DEVICE`, and `flush_kern_dcache_area` invalidates I-cache then falls into the DMA invalidation path.

## Dependencies
It depends on CP15 maintenance operations, VM flags from `<asm/page.h>`, and generic assembler/proc macros.

## Integration Points
`Makefile` builds it for `CONFIG_CPU_CACHE_V4WT`, which `Kconfig` selects for ARM920/922/925/1020-style write-through cache models. Its symbols form the low-level cache API for those CPU backends.

## Risks
The comment notes the D-cache limit threshold still needs benchmarking, so the performance crossover is heuristic. Functional correctness depends on the assumption that the write buffer is not enabled; violating that assumption would undermine the write-through maintenance model.

## Test/Build Signals
Build signal is `CONFIG_CPU_CACHE_V4WT`. Runtime validation comes from correct instruction-cache visibility and DMA behavior on write-through v4 cores; this assembly file has no explicit diagnostics.
