# Research: sources/linux/arch/sparc/kernel/iommu.c

## Purpose
Provides the generic SPARC64 IOMMU-backed DMA implementation. It initializes the software and hardware translation tables, allocates per-device DVMA mappings, manages streaming-buffer flushes and optional IOMMU contexts, and publishes the architecture DMA ops table.

## Important APIs/Data Structures
- `struct iommu` owns the software bitmap table (`tbl`), dummy page, page table, context bitmap, and hardware register addresses.
- Key helpers include `iommu_table_init()`, `iommu_flushall()`, `alloc_npages()`, `iommu_alloc_ctx()/iommu_free_ctx()`, and `strbuf_flush()`.
- DMA operations are implemented by `dma_4u_alloc_coherent()`, `dma_4u_free_coherent()`, `dma_4u_map_phys()/unmap_phys()`, `dma_4u_map_sg()/unmap_sg()`, sync helpers, and `dma_4u_supported()`.
- Publishes `const struct dma_map_ops *dma_ops = &sun4u_dma_ops`.

## Control Flow
- `iommu_table_init()` allocates the bitmap, initializes pools through `iommu_tbl_pool_init()`, allocates a dummy backing page, allocates the IOMMU page table, and pre-fills every entry with the dummy translation.
- Mapping paths allocate bitmap space with `alloc_npages()`, optionally allocate an IOMMU context, encode IOPTE protections, and fill page-table entries.
- Unmap and sync paths derive the mapping range, optionally flush the streaming buffer, convert live IOPTEs back to dummy entries, free the context, and release the bitmap range.
- Scatter-gather mapping merges adjacent DMA segments when address contiguity, max segment size, and boundary rules permit it; failures back out all staged mappings.

## Dependencies
- Builds on `iommu-common.c` and `iommu_common.h`.
- Uses SPARC64 MMIO/ASI helpers, device archdata fields (`iommu`, `stc`, NUMA node), scatterlist helpers, and optional PCI-specific `ali_sound_dma_hack()`.

## Integration Points
- Core DMA implementation for sun4u-style SPARC64 devices.
- Interacts with hardware streaming buffers (`struct strbuf`) and with the common allocator for map-entry management.

## Risks
- Incorrect context or streaming-buffer handling can create stale-device-data or cross-device aliasing bugs.
- The code intentionally leaves invalidated entries pointing at a dummy page rather than marking them invalid, so callers must rely on the bitmap lifecycle.
- Some paths explicitly note limited MMIO-path test confidence (`DMA_ATTR_MMIO` case).

## Test/Build Signals
- Build signal is exported `dma_ops` and successful compilation with architecture DMA headers.
- Runtime signals include coherent DMA allocation success, correct SG merging/unmapping, and absence of `DMA_MAPPING_ERROR`, IOMMU allocation failures, or streaming-buffer timeout warnings.
