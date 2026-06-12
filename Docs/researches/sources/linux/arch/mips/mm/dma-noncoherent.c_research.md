# Research: sources/linux/arch/mips/mm/dma-noncoherent.c

## Purpose
This file implements the architecture-specific DMA cache-maintenance hooks for non-coherent MIPS systems.

## Important APIs/Data Structures
Important APIs are `arch_dma_prep_coherent()`, `arch_dma_set_uncached()`, `arch_sync_dma_for_device()`, `arch_sync_dma_for_cpu()`, and `arch_setup_dma_ops()`. Internally the key decision point is `cpu_needs_post_dma_flush()`, which identifies CPUs whose speculative fills require a CPU-side invalidate after DMA completion.

## Control Flow
The file converts DMA direction into the appropriate cache operation, handles highmem by walking each backing page in `dma_sync_phys()`, and optionally performs a second CPU-side invalidate after inbound DMA on CPUs that may have speculatively filled stale lines. The uncached setup helper simply remaps a virtual address through the uncached segment base.

## Dependencies
It depends on the generic DMA mapping framework, MIPS cache-maintenance primitives such as `dma_cache_wback_inv()`, and CPU feature/type detection. Visible compile-time dependencies include `<linux/dma-direct.h>`, `<linux/dma-map-ops.h>`, `<linux/highmem.h>`, `<asm/cache.h>`, `<asm/cpu-type.h>`, `<asm/io.h>`.

## Integration Points
These hooks plug into the generic DMA-direct and DMA-map-op layers whenever `CONFIG_DMA_NONCOHERENT` selects this backend for MIPS.

## Risks
The core risk is stale cache state around inbound DMA. The CPU whitelist plus `cpu_has_maar` fallback must correctly capture which machines can speculatively fetch data, otherwise drivers may see stale buffers even though they used the normal DMA API correctly.

## Test/Build Signals
Build signals are successful selection through `arch/mips/mm/Makefile` and clean linkage into DMA-direct. Runtime confidence comes from correct device/CPU visibility for DMA buffers across all supported directions and highmem/non-highmem mappings.
