# Research: sources/linux/drivers/parisc/iommu-helpers.h

## Purpose
`iommu-helpers.h` provides shared inline scatter/gather mapping helpers for PA-RISC IOMMU drivers. It coalesces physically contiguous scatterlist entries into DMA streams, allocates I/O virtual page ranges, and fills I/O page-directory entries through driver-provided callbacks.

## Important APIs/Data Structures
- `iommu_coalesce_chunks()` scans an SG list, finds DMA stream boundaries, calls an IOMMU allocator callback, and marks stream heads by storing `PIDE_FLAG | pdir_index | offset` in `sg_dma_address()`.
- `iommu_fill_pdir()` consumes those marked stream heads, fills page-directory entries through `iommu_io_pdir_entry()`, and converts stream heads into final DMA addresses/lengths.
- The helpers operate on `struct ioc`, `struct scatterlist`, DMA segment constraints, `IOVP_*` constants, and the `PIDE_FLAG` convention supplied by the including IOMMU driver.

## Control Flow
The intended control flow is two-pass SG mapping. First, `iommu_coalesce_chunks()` clears DMA metadata, grows each stream while virtual addresses are contiguous and segment size/boundary rules permit, allocates a pdir range for the aligned stream length, and stores a flagged pdir index in the stream head. Second, `iommu_fill_pdir()` walks the original entries, detects each flagged head, initializes the returned DMA address/length, and writes one pdir entry per I/O page while accumulating DMA length on the coalesced head.

## Dependencies
The header depends on Linux scatterlist and DMA segment APIs, prefetch support, `PIDE_FLAG`, `IOVP_SHIFT`, `IOVP_SIZE`, `IOVP_MASK`, `KERNEL_SPACE`, and optional `ZX1_SUPPORT`/`IOMMU_MAP_STATS` definitions from the including driver.

## Integration Points
`sba_iommu.c` includes this header after defining `PIDE_FLAG` and uses both helpers in `sba_map_sg()`. The callback shape allows other PA-RISC IOMMU implementations with different pdir entry formats or allocators to share the same coalescing logic.

## Risks
The helpers rely on a non-obvious in-band `sg_dma_address()` flag and temporarily start `dma_sg` one entry before the list head. Incorrect include-time constants or callback behavior can corrupt DMA metadata. Coalescing uses `sg_virt()` for contiguity, so it assumes the SG list has valid kernel virtual mappings.

## Test/Build Signals
Build validation is through IOMMU drivers that include it with the required macros. Runtime tests should exercise multi-entry SG lists with contiguous and non-contiguous buffers, max segment size and boundary limits, first-entry offsets, and successful map/unmap symmetry in `sba_iommu.c`.
