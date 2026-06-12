# Research: sources/linux/arch/arm/mm/cache-fa.S
## Purpose
This file implements cache maintenance primitives for Faraday FA52x/FA62x ARMv4-compatible cores. It supplies full-cache, range, coherency, and DMA cache operations tuned to Faraday cache geometry and CP15 maintenance opcodes.

## Important APIs/Data Structures
- Exported functions: `fa_flush_icache_all`, `fa_flush_kern_cache_all`, `fa_flush_user_cache_range`, `fa_coherent_{kern,user}_range`, `fa_flush_kern_dcache_area`, `fa_dma_{map,unmap}_area`, `fa_dma_flush_range`.
- Internal range helpers: `fa_dma_inv_range`, `fa_dma_clean_range`.
- Constants: `CACHE_DLINESIZE`, `CACHE_DSIZE`, `CACHE_DLIMIT`.

## Control Flow
Whole-cache operations use CP15 `c7` clean/invalidate commands and optionally invalidate I-cache, BTB, and prefetch state for executable mappings. Range operations decide between whole-cache flush and per-line iteration based on `CACHE_DLIMIT`, then align addresses and walk line by line. DMA map/unmap dispatches to clean, invalidate, or flush helpers based on DMA direction.

## Dependencies
The file depends on ARM assembler macros, `proc-macros.S`, VM flag definitions from `<asm/page.h>`, and cache-maintenance opcode semantics of Faraday-compatible CP15 implementations.

## Integration Points
`Kconfig` exposes it through `CPU_CACHE_FA`, and `Makefile` builds `cache-fa.o` accordingly. It integrates with the generic ARM cache function table through the symbol names expected by the corresponding `proc-fa526` backend and DMA/cacheflush infrastructure.

## Risks
Threshold-based whole-cache fallback is heuristic (`FIXME` notes the limit is estimated), so performance may not be optimal. Because the implementation is assembly and architecture-specific, any mismatch in cache line size, cache size, or opcode semantics would directly break coherency or DMA correctness.

## Test/Build Signals
Build signal is `CONFIG_CPU_CACHE_FA`. Runtime signals are correct executable-cache coherency and DMA behavior on FA526-class systems; there are no internal asserts or counters, so issues would surface as stale instruction fetches or DMA data corruption.
