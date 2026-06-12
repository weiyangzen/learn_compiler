# Research: sources/linux/kernel/dma/direct.h

## Purpose
`direct.h` declares and inlines the direct DMA mapping helpers shared by the generic DMA subsystem. It provides prototypes for direct operations and fast inline implementations for single physical map/unmap and sync paths.

## Important APIs and Data Structures
- Prototypes cover sgtable, mmap, need-sync, scatterlist map/unmap/sync, RAM range validation, and maximum mapping size helpers.
- `dma_direct_sync_single_for_device()` performs SWIOTLB and architecture device-side sync.
- `dma_direct_sync_single_for_cpu()` performs architecture CPU-side sync, optional flush, CPU-all sync, and SWIOTLB CPU sync.
- `dma_direct_map_phys()` maps a physical address to a DMA address, choosing SWIOTLB bounce, MMIO identity mapping, unencrypted translation, or regular `phys_to_dma()`.
- `dma_direct_unmap_phys()` performs CPU sync and SWIOTLB unmap for direct physical mappings.

## Control Flow
Compile-time conditionals provide real prototypes only when the relevant architecture sync hooks or SWIOTLB are enabled, otherwise no-op inline functions are used. `dma_direct_map_phys()` first handles forced bounce and confidential-computing shared attributes, validates DMA capability, optionally bounces through SWIOTLB for mask or kmalloc alignment limitations, performs cache maintenance for noncoherent devices, and returns `DMA_MAPPING_ERROR` on unsupported or overflowing mappings. Unmap reverses the operation unless attributes indicate MMIO or required coherent mappings that do not need SWIOTLB handling.

## Dependencies
The header depends on `linux/dma-direct.h`, memory remap types, SWIOTLB helpers, architecture cache sync hooks, DMA capability helpers, device coherency state, and DMA attributes.

## Integration Points
`direct.c` includes this header for its streaming mapping implementation, and generic mapping code can use the inline single-map helpers on direct paths. The header is the performance-sensitive layer for common single-buffer DMA operations.

## Risks
Attribute combinations matter: `DMA_ATTR_CC_SHARED`, `DMA_ATTR_MMIO`, and `DMA_ATTR_REQUIRE_COHERENT` can force errors or skip cleanup. Incorrect flush argument use can leave noncoherent devices or CPUs with stale data. SWIOTLB force-bounce and active-bounce cases must stay aligned with allocation and unmap semantics.

## Test/Build Signals
Build signals include compiling with and without SWIOTLB and architecture sync hooks. Runtime signals include direct mapping success/failure under device masks, SWIOTLB fallback for unaddressable buffers, noncoherent sync behavior, MMIO mapping attributes, and overflow warnings from `dev_WARN_ONCE()`.
