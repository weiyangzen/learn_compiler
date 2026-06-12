# Research: sources/linux/arch/arm64/mm/dma-mapping.c

## Purpose
This file implements ARM64 DMA cache-maintenance hooks and device DMA-ops setup.

## Important APIs/Data Structures
The APIs are `arch_sync_dma_for_device()`, `arch_sync_dma_for_cpu()`, `arch_dma_prep_coherent()`, and `arch_setup_dma_ops()`. They operate on physical addresses or pages and use the device's `dma_coherent` flag plus cache line size information.

## Control Flow
For device handoff, the code cleans the CPU cache lines covering the buffer to PoC without an immediate sync. For CPU handoff, it invalidates cache lines unless the direction is `DMA_TO_DEVICE`. Coherent allocation prep cleans a page range, and DMA-ops setup validates the architecture minimum alignment against the CPU cache writeback granule before marking the device and delegating to Xen setup.

## Dependencies
It depends on DMA-map interfaces, cacheflush primitives implemented in [`sources/linux/arch/arm64/mm/cache.S`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/mm/cache.S), and Xen DMA setup hooks. It is built through [`sources/linux/arch/arm64/mm/Makefile`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/mm/Makefile).

## Integration Points
This file is the architecture backend used by the generic DMA API on ARM64 and by Xen-aware platforms. It connects CPU cache-maintenance policy to device-visible DMA semantics.

## Risks
The key risk is applying the wrong clean/invalidate policy for the DMA direction, which would show up as stale-device or stale-CPU data. The alignment taint warning also signals a platform-integration hazard rather than a local logic bug.

## Test/Build Signals
Signals are correct device DMA behavior, no stale data on streaming mappings, and expected warnings only on out-of-spec cache-granule configurations.
