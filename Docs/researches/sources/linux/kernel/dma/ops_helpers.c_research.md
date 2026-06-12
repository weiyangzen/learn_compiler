# Research: sources/linux/kernel/dma/ops_helpers.c

## Purpose
`ops_helpers.c` provides reusable helper implementations for DMA mapping backends whose allocated buffers are backed by normal pages in the direct kernel mapping or vmalloc mappings.

## Important APIs/Data Structures
- `dma_common_vaddr_to_page()` converts a CPU virtual address to a `struct page`, using `vmalloc_to_page()` for vmalloc addresses and `virt_to_page()` otherwise.
- `dma_common_get_sgtable()` builds a single-entry `sg_table` for an already allocated DMA buffer.
- `dma_common_mmap()` maps coherent DMA memory into a userspace VMA.
- `dma_common_alloc_pages()` allocates contiguous or page-allocator memory and maps it for DMA through IOMMU or `ops->map_phys`.
- `dma_common_free_pages()` unmaps a page allocation and releases it through the contiguous allocator helper.

## Control Flow
The sgtable helper resolves the backing page, allocates one scatterlist entry, and points it at the page-aligned buffer size. The mmap helper adjusts VMA protections through `dma_pgprot()`, lets device-coherent memory handle special cases, validates VMA offsets, and remaps PFNs. The page allocator first tries `dma_alloc_contiguous()`, falls back to `alloc_pages_node()`, maps the physical range for DMA with `DMA_ATTR_SKIP_CPU_SYNC`, zeroes the allocation on success, and unwinds on mapping failure. The free helper performs the symmetric unmap and calls `dma_free_contiguous()`.

## Dependencies
- DMA backend interfaces from `linux/dma-map-ops.h` and IOMMU helpers from `linux/iommu-dma.h`.
- Page, vmalloc, VMA, remap, and contiguous allocation helpers supplied by the broader kernel memory subsystem.
- `CONFIG_MMU` controls whether `dma_common_mmap()` can produce a real userspace mapping.

## Integration Points
- Used by DMA ops implementations as default `get_sgtable`, `mmap`, `alloc_pages`, and `free_pages` behavior.
- Bridges coherent DMA allocations into userspace mappings and scatter-gather representation.
- Works with IOMMU DMA by calling `iommu_dma_map_phys()` and `iommu_dma_unmap_phys()` when a device is IOMMU-backed.

## Risks
- These helpers assume the CPU address has a valid `struct page`; unusual coherent allocations without normal page backing are unsafe for sgtable export.
- `dma_common_mmap()` must reject out-of-range VMA offsets to avoid mapping beyond the allocation.
- The non-IOMMU allocation path assumes a valid `ops->map_phys`/`ops->unmap_phys` implementation when used by a backend.
- Zeroing uses `page_address(page)`, so callers must only use it for memory with a direct kernel address.

## Test/Build Signals
- Build signals come from successful compilation under MMU and non-MMU configurations.
- Runtime signals include successful coherent buffer mmap, single-entry sgtable creation, and clean failure on invalid VMA offsets.
- Allocation tests should cover contiguous allocation success, fallback page allocation, DMA mapping failure unwind, and symmetric unmap/free behavior.
