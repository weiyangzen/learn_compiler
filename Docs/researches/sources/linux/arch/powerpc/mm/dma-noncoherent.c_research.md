# Research: sources/linux/arch/powerpc/mm/dma-noncoherent.c

## Purpose
Provides cache-maintenance hooks for non-coherent DMA on PowerPC. It makes CPU-visible memory consistent before device access and after device writes.

## Important APIs and Data Structures
- Public hooks are `arch_sync_dma_for_device()`, `arch_sync_dma_for_cpu()`, and `arch_dma_prep_coherent()`.
- Internal helpers `__dma_sync()`, `__dma_sync_page()`, and `__dma_sync_page_highmem()` encapsulate direction-specific flush/invalidate logic.
- The code operates on physical addresses, `struct page`, and `enum dma_data_direction`.

## Control Flow
Direction handling is centralized in `__dma_sync()`: `DMA_TO_DEVICE` cleans dcache, `DMA_FROM_DEVICE` invalidates if cacheline aligned or flushes otherwise, and `DMA_BIDIRECTIONAL` does writeback plus invalidate. Page-based wrappers translate the physical address to virtual access, with a highmem-specific loop that atomically kmaps each segment without sleeping.

`arch_sync_dma_for_device()` and `arch_sync_dma_for_cpu()` both dispatch to the same page-sync path. `arch_dma_prep_coherent()` simply flushes the page backing a newly coherent buffer.

## Dependencies
Depends on generic DMA direct/map APIs, highmem mapping, PowerPC cache flush helpers, and page conversion routines. The file assumes platform cacheline sizing via `L1_CACHE_BYTES`.

## Integration Points
This is the architecture backend used by generic DMA code when non-coherent PowerPC platforms map or prepare buffers. Drivers do not call the internal helpers directly; they arrive through the DMA API.

## Risks
The alignment distinction in `DMA_FROM_DEVICE` is important: invalidating misaligned lines could drop unrelated dirty data. Highmem synchronization is also fragile because it uses atomic mapping under IRQ disable and must segment multi-page buffers correctly.

## Test and Build Signals
Build branches depend on `CONFIG_HIGHMEM`. Runtime validation is mostly indirect through correct DMA API behavior on non-coherent systems; there are no explicit self-tests in this file.
