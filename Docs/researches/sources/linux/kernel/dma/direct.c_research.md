# Research: sources/linux/kernel/dma/direct.c

## Purpose
`direct.c` implements direct DMA mapping operations for systems that map CPU physical memory directly into device DMA space without a full IOMMU path. It handles coherent allocations, noncoherent cache maintenance, SWIOTLB bounce fallback, CMA/atomic/global pools, mmap/sgtable support, DMA mask validation, P2P scatterlist mapping, and DMA range offset setup.

## Important APIs and Data Structures
- `zone_dma_limit` defines the architecture-adjustable low DMA zone limit.
- `dma_direct_get_required_mask()` computes the mask needed to address all RAM.
- `dma_coherent_ok()` validates that a physical allocation is addressable by a device.
- Allocation/free APIs include `dma_direct_alloc()`, `dma_direct_free()`, `dma_direct_alloc_pages()`, and `dma_direct_free_pages()`.
- Streaming APIs include `dma_direct_map_sg()` plus sync/unmap helpers conditionally compiled in this file.
- User mapping helpers include `dma_direct_get_sgtable()`, `dma_direct_can_mmap()`, and `dma_direct_mmap()`.
- Capability helpers include `dma_direct_supported()`, `dma_direct_all_ram_mapped()`, `dma_direct_max_mapping_size()`, `dma_direct_need_sync()`, and `dma_direct_set_offset()`.

## Control Flow
Allocation chooses GFP DMA zone flags from device masks, tries SWIOTLB allocation when required, then CMA, then page allocator fallback while checking addressability. Noncoherent allocations may delegate to architecture allocation, use a global coherent pool, remap pages with appropriate page protections, or mark direct mappings uncached. Confidential-computing paths decrypt memory for DMA and re-encrypt on free when required. Nonblocking allocations that need remap/decrypt use atomic coherent pools.

Scatterlist mapping walks each SG entry, handles PCI P2P cases, maps ordinary pages through `dma_direct_map_phys()`, marks bus-address entries, flushes noncoherent syncs, and unmaps partial results on error. Mmap first checks per-device/global coherent pools and then remaps direct PFNs. Range-map helpers validate whether all RAM is covered by a device DMA range map.

## Dependencies
The file depends on generic DMA mapping internals, `direct.h` inline helpers, SWIOTLB, CMA, coherent pools, remap helpers, architecture cache/uncached/decryption hooks, PCI P2PDMA, memblock/max_pfn, scatterlist APIs, and bus DMA range maps.

## Integration Points
`kernel/dma/Makefile` builds this file with `CONFIG_HAS_DMA`. Generic DMA mapping code uses these direct operations when devices bypass IOMMU or architectures select direct mapping. `contiguous.c`, `coherent.c`, `pool.c`, `remap.c`, and SWIOTLB provide allocation and bounce services used here.

## Risks
Addressability decisions must consider coherent masks, bus limits, encryption masks, range maps, and SWIOTLB state; mistakes cause devices to DMA outside reachable memory. Error paths around decryption/remapping can intentionally leak pages if re-encryption fails. Noncoherent cache sync ordering is architecture-sensitive. P2P DMA paths must distinguish bus addresses from CPU physical mappings. `dma_direct_set_offset()` warns that driver calls are bugs because firmware should describe DMA ranges.

## Test/Build Signals
Build coverage varies with `CONFIG_SWIOTLB`, `CONFIG_DMA_CMA`, `CONFIG_DMA_COHERENT_POOL`, `CONFIG_DMA_GLOBAL_POOL`, `CONFIG_DMA_DIRECT_REMAP`, architecture sync hooks, and confidential-computing hooks. Runtime signals include successful coherent and streaming mappings under constrained DMA masks, SWIOTLB bounce use, noncoherent cache syncs, mmap of DMA buffers, P2PDMA SG mapping, and warnings for DMA mask overflow.
