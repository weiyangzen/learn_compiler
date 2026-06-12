# Research: sources/linux/kernel/dma/contiguous.c

## Purpose
`contiguous.c` integrates the Contiguous Memory Allocator (CMA) with the DMA mapping framework. It reserves global, per-NUMA, and device-specific contiguous memory areas and provides allocation/free helpers for DMA buffers that need physically contiguous pages.

## Important APIs and Data Structures
- `dma_contiguous_areas[]` and `dma_contiguous_areas_num` track CMA areas for later consumers.
- `dma_contiguous_default_area` is the fallback global CMA area.
- `dma_contiguous_get_area_by_idx()` exports indexed CMA area lookup.
- Boot parsers handle `cma=`, `numa_cma=`, and `cma_pernuma=`.
- `dma_contiguous_reserve()` reserves default and NUMA CMA areas during early boot.
- `dma_contiguous_reserve_area()` creates a custom CMA area.
- `dma_alloc_from_contiguous()` and `dma_release_from_contiguous()` wrap `cma_alloc()` and `cma_release()`.
- `dma_alloc_contiguous()` and `dma_free_contiguous()` provide higher-level fallback allocation/free for DMA direct paths.

## Control Flow
Early boot parameters capture requested CMA sizes and address ranges. During reservation, NUMA areas are declared first, then the default global area is selected from command line or config size rules and declared through CMA. Device tree reserved-memory setup validates reusable, mapped `shared-dma-pool` nodes, initializes CMA from reserved memory, sets the default area for `linux,cma-default`, and inserts the area into the global list.

At allocation time, device-specific CMA is preferred. One-page requests bypass default/NUMA CMA to avoid wasting CMA pages. NUMA-specific pools are tried before the global pool when available and allowed by GFP flags. Freeing first tries the device pool, then NUMA pools, then the default pool, and finally falls back to `__free_pages()` if the pages are not from any CMA area.

## Dependencies
This file depends on memblock-era CMA declaration, device tree reserved memory, NUMA helpers, `struct device` CMA fields, GFP blocking rules, and architecture hook `dma_contiguous_early_fixup()`.

## Integration Points
`direct.c` calls `dma_alloc_contiguous()` and `dma_free_contiguous()` as part of direct DMA allocation. Device tree `shared-dma-pool` nodes bind devices to `dev->cma_area`. Boot configuration from `kernel/dma/Kconfig` controls default sizes and alignment.

## Risks
CMA allocation can sleep and is skipped in non-blocking GFP contexts. Alignment and sizing choices affect reserved memory pressure. Freeing must correctly identify the originating CMA area; otherwise it falls back to buddy freeing. Device tree default CMA is skipped when `cma=` was provided, and invalid NUMA command-line entries only warn. The code's area list has a fixed maximum and insertion failures leave areas usable but not indexed.

## Test/Build Signals
Build coverage requires `CONFIG_DMA_CMA`, with NUMA paths under `CONFIG_DMA_NUMA_CMA` and DT paths under `CONFIG_OF_RESERVED_MEM`. Runtime signals include `cma=` and NUMA CMA boot parameters, reserved-memory `shared-dma-pool` nodes, successful large coherent/direct DMA allocations, and CMA release/fallback behavior.
