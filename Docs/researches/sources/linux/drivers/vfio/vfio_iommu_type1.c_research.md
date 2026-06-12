# Research: sources/linux/drivers/vfio/vfio_iommu_type1.c

## Purpose
This file implements the legacy VFIO Type1 IOMMU backend. It maps userspace virtual memory into IOMMU domains, pins and unpins pages, tracks DMA mappings and dirty pages, manages IOVA apertures/reserved regions, supports emulated IOMMU groups, and exposes DMA read/write helpers for VFIO devices.

## Important APIs/data structures
`struct vfio_iommu` stores domain lists, valid IOVA ranges, a DMA mapping rb-tree, device tracking, dirty tracking state, page-size bitmap, and group counters. `struct vfio_domain` wraps an `iommu_domain` and compatible groups. `struct vfio_dma` describes a userspace DMA mapping with IOVA, virtual address, size, prot flags, pinned PFN tree, bitmap, mm, task, and accounting state. `struct vfio_iommu_group`, `struct vfio_iova`, and `struct vfio_pfn` track attached groups, valid IOVA ranges, and external pinned pages. The exported backend is `vfio_iommu_driver_ops_type1`.

## Control flow
Open allocates and initializes the Type1 container and records v1/v2 mode. `VFIO_IOMMU_MAP_DMA` validates flags, overflow, alignment, IOVA availability, and duplicates, then creates a `vfio_dma`, accounts against mapping limits, pins pages when domains exist, maps them to all domains, and optionally allocates dirty bitmaps. `VFIO_IOMMU_UNMAP_DMA` validates unmap modes, returns dirty bitmaps when requested, unmaps IOMMU entries, unpins pages, and updates accounting. Attach allocates an IOMMU domain for a representative group device, checks interrupt remapping, aperture and reserved-region conflicts, shares compatible domains when possible, replays existing mappings, installs MSI cookies, and updates valid IOVA ranges. Detach removes groups/domains, unmaps mappings when the last physical domain leaves, and refreshes apertures/reservations.

Dirty tracking starts by allocating bitmaps for all mappings, stops by freeing them, and reports per-IOVA ranges. External pin/unpin operations use the `vfio_pfn` tree and can promote dirty tracking scope when groups declare pinned-page dirty tracking.

## Dependencies
The file depends on the Linux IOMMU API, mm/page pinning APIs, rbtree/list helpers, workqueue/kthread mm helpers, overflow checks, VFIO internal container APIs, and VFIO UAPI definitions. Module parameters control unsafe interrupts, hugepage use, and DMA entry limits.

## Integration points
VFIO container code calls the backend through `vfio_iommu_driver_ops`. VFIO devices use the backend through generic `vfio_pin_pages()`, `vfio_unpin_pages()`, and `vfio_dma_rw()` paths. IOMMU drivers supply domains, geometry, reserved regions, MSI cookies, and cache-coherency enforcement. Userspace observes this file through Type1 IOMMU ioctls and migration dirty logging capabilities.

## Risks
This file is a major DMA isolation boundary. Bugs in IOVA validation, reserved-region exclusion, page pin accounting, or unmap paths can expose host memory or leak pins. Interrupt remapping checks gate unsafe platforms unless explicitly overridden. Dirty bitmap sizing is capped to avoid oversized bitmaps, and vaddr invalidation paths restrict attach/pin/rw while addresses are being updated. Domain sharing is subtle because compatible IOMMU ops and cache coherency must match.

## Test/build signals
Build requires VFIO container and IOMMU support. Runtime signals include `VFIO_CHECK_EXTENSION` for Type1 modes, correct `VFIO_IOMMU_GET_INFO` page sizes and caps, successful DMA map/unmap across attached groups, rejection of reserved or out-of-aperture IOVAs, correct dirty page start/report/stop behavior in v2 mode, and no leaked pinned pages after detach/release.
