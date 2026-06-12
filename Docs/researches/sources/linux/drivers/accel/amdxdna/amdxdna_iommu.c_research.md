# Research: sources/linux/drivers/accel/amdxdna/amdxdna_iommu.c

## Purpose
- Implements the optional force-IOVA mode for AMD XDNA devices, including IOVA allocation, shmem BO mapping or unmapping, and small kernel-memory allocations inside an attached IOMMU domain.

## Important APIs/Data Structures
- Public entry points: `amdxdna_iommu_init()`, `amdxdna_iommu_fini()`, `amdxdna_iommu_map_bo()`, `amdxdna_iommu_unmap_bo()`, `amdxdna_iommu_alloc()`, `amdxdna_iommu_free()`.
- Internal allocator: `amdxdna_iommu_alloc_iova()`.
- Uses `xdna->domain`, `xdna->group`, and the `iovad` allocator state.

## Control Flow
- `amdxdna_iommu_init()` only enables this path when an IOMMU group exists and the `force_iova` module parameter is true; then it allocates a paging domain, initializes the IOVA allocator from the domain page size, and attaches the group.
- `amdxdna_iommu_map_bo()` only maps shmem-backed share or device-heap BOs, creates an IOVA, maps the BO’s SG table into the domain, and stores the resulting DMA address in the GEM object.
- `amdxdna_iommu_unmap_bo()` releases both the IOMMU mapping and the IOVA slot.
- `amdxdna_iommu_alloc()` and `amdxdna_iommu_free()` allocate raw pages, map them into the IOMMU domain, and free both pages and IOVA state later.

## Dependencies
- Depends on Linux IOMMU and IOVA subsystems and on `amdxdna_gem.h` for BO type inspection.
- The BO open or close path in `amdxdna_gem.c` is its main caller.

## Integration Points
- Provides the alternate addressing model when SVA or PASID is not used and `force_iova` is requested.
- The generic AMD XDNA device object exposes whether this mode is active through helpers in `amdxdna_pci_drv.h`.

## Risks
- The mode is off by default and relatively special-case; uncommon code paths often have weaker runtime coverage.
- Partial map failures must free both SG mappings and IOVA state correctly; otherwise later allocations can leak aperture space.

## Test/Build Signals
- Build signals: correct linkage against IOMMU paging-domain and IOVA-cache helpers.
- Runtime signals: successful domain attach in force-IOVA mode, valid `dma_addr` assignments on BO open, and clean unmap during BO teardown.
