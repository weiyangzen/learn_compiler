# Research: sources/linux/arch/arm/mm/dma.h

## Purpose
- Declares the private ARM cache-maintenance hooks used by DMA mapping code and selects either direct glue symbols or the runtime `cpu_cache` dispatch table depending on cache configuration.

## Important APIs/Data Structures
- Header guard `DMA_H`.
- Macros `dmac_map_area` and `dmac_unmap_area`.
- Extern declarations for `dmac_map_area(const void *, size_t, int)` and `dmac_unmap_area(const void *, size_t, int)` when `MULTI_CACHE` is not enabled.

## Control Flow
- There is no runtime control flow; preprocessor branches decide whether DMA cache maintenance resolves to architecture glue symbols or to function pointers inside `cpu_cache`.
- The comments explicitly mark these interfaces as private to the DMA mapping API so other code should not call them directly.

## Dependencies
- Includes `asm/glue-cache.h` for the `_CACHE` symbol-selection mechanism.
- When `MULTI_CACHE` is enabled, depends on the active `cpu_cache` table shape from the ARM cache subsystem.

## Integration Points
- Included by both `dma-mapping.c` and `dma-mapping-nommu.c` to abstract CPU-cache maintenance.
- Ties the DMA subsystem to the cache backend registration established in `cache.c` and CPU setup code.

## Risks
- Small header changes here can reroute all ARM DMA cache maintenance to the wrong symbols.
- Because it is private infrastructure, accidental external use would bypass higher-level DMA ownership rules and invite subtle corruption.

## Test/Build Signals
- Build failures usually present as missing `_CACHE_dma_*` or `cpu_cache`-member mismatches.
- Runtime signals mirror DMA coherency bugs across the whole architecture rather than a single driver.
