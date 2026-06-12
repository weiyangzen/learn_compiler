# Research: sources/linux/arch/arm/mm/cache-v4.S
## Purpose
This file provides the minimal ARMv4 cache-maintenance backend, including whole-cache flushes and mostly no-op coherence helpers for simple CPUs or configurations with limited CP15 cache support.

## Important APIs/Data Structures
- Exported symbols: `v4_flush_icache_all`, `v4_flush_kern_cache_all`, `v4_flush_user_cache_all`, `v4_flush_user_cache_range`, `v4_coherent_{kern,user}_range`, `v4_flush_kern_dcache_area`, `v4_dma_{flush,map,unmap}_area`.
- Uses CP15 `c7` whole-cache flushes when `CONFIG_CPU_CP15` is enabled.

## Control Flow
Most functions either return immediately or issue a single whole-cache flush. `v4_flush_kern_cache_all` and `v4_flush_user_cache_range` both degrade to flushing the whole I+D cache when CP15 is present. `v4_dma_unmap_area` conditionally calls `v4_dma_flush_range` unless the direction is `DMA_TO_DEVICE`.

## Dependencies
It depends on assembler/linkage support, `proc-macros.S`, DMA direction constants, and optional CP15 cache-control availability.

## Integration Points
`Makefile` includes it for `CONFIG_CPU_CACHE_V4`, and `Kconfig` selects that backend for early ARMv4/ARMv4T-class CPUs. Its symbols are part of the cache API selected by the corresponding `proc-*` CPU backend.

## Risks
The backend is intentionally blunt: range operations often flush everything or do nothing. That is acceptable only for the small/cacheless or simple-cache CPUs targeted here; wider use would be inefficient or wrong for aliasing/coherency-sensitive systems.

## Test/Build Signals
Build signal is `CONFIG_CPU_CACHE_V4`. Runtime signal is basic instruction/data visibility and DMA correctness on CPUs that match this simplistic cache model; there are no built-in diagnostics.
