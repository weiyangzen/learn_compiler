# Research: sources/linux/arch/hexagon/kernel/dma.c

## Purpose
This file provides Hexagon-specific DMA cache-maintenance hooks and initializes the architecture-wide coherent DMA pool. It adapts generic DMA directions to the cache operations required by the Hexagon memory model.

## Important APIs/Data Structures
The main runtime API is `arch_sync_dma_for_device(phys_addr_t paddr, size_t size, enum dma_data_direction dir)`, which translates physical addresses with `phys_to_virt()` and dispatches to `hexagon_clean_dcache_range`, `hexagon_inv_dcache_range`, or `flush_dcache_range`. The init hook `hexagon_dma_init()` calls `dma_init_global_coherent(PFN_PHYS(max_low_pfn), hexagon_coherent_pool_size)` and is registered with `core_initcall`.

## Control Flow
`arch_sync_dma_for_device()` is a direction-based switch: writeback for `DMA_TO_DEVICE`, invalidate for `DMA_FROM_DEVICE`, full flush for `DMA_BIDIRECTIONAL`, and `BUG()` on invalid direction. During early init, `hexagon_dma_init()` seeds the coherent pool from the low-memory carveout prepared by MM initialization.

## Dependencies
The file depends on generic DMA interfaces from `<linux/dma-map-ops.h>`, memory sizing state from `<linux/memblock.h>`, and page helpers from `<asm/page.h>`. It also assumes cache-flush primitives and `max_low_pfn` policy established elsewhere in the Hexagon MM code.

## Integration Points
It integrates with generic DMA mapping code through the architecture sync hook and with `mm/init.c`, whose comment is referenced explicitly as the source of the 16 MB coherent reservation. Device drivers never call this file directly but rely on the arch DMA backend to make cache state coherent.

## Risks
Incorrect cache maintenance direction or pool placement causes stale-data DMA bugs that can be intermittent and device-specific. The `BUG()` default also makes bad direction propagation fatal rather than recoverable.

## Test/Build Signals
Build signals are straightforward because the file is only compiled when `CONFIG_HAS_DMA` enables `dma.o` in the Hexagon kernel Makefile. Runtime validation comes from DMA-capable driver behavior and from successful coherent allocation out of the reserved low-memory pool.
