# Research: sources/linux/drivers/iommu/iommufd/pages.c

## Purpose

`pages.c` implements the PFN storage and movement engine underneath `io_pagetable`. It pins user/file/dmabuf memory, accounts pinned pages, batches PFNs, maps/unmaps them into IOMMU domains, maintains xarray storage for in-kernel accesses, supports access read/write helpers, and handles dmabuf revocation.

## Important APIs/Data Structures

- `struct iopt_pages` is the central PFN provider. A PFN may be stored in `pinned_pfns`, in an IOMMU domain, or only at its original source.
- `struct pfn_batch` compresses runs of contiguous PFNs and distinguishes CPU memory from MMIO/dmabuf-backed PFNs.
- `struct pfn_reader_user`, `struct pfn_reader_dmabuf`, and `struct pfn_reader` abstract reading PFNs from user memory, memfd/file folios, dmabuf physical ranges, xarray storage, or existing domains.
- `iopt_alloc_user_pages()`, `iopt_alloc_file_pages()`, and `iopt_alloc_dmabuf_pages()` create `iopt_pages` objects for each backing source.
- `iopt_pages_update_pinned()` implements three accounting modes: none, per-user locked VM, and VFIO-compatible mm locked VM.
- `iopt_area_fill_domain()`, `iopt_area_fill_domains()`, `iopt_area_unfill_domain()`, and `iopt_area_unfill_domains()` populate or remove IOMMU domain mappings.
- `iopt_pages_fill_xarray()` and `iopt_pages_unfill_xarray()` manage the access xarray tier.
- `iopt_area_add_access()` and `iopt_area_remove_access()` pin/unpin ranges for in-kernel access users.
- `iopt_pages_rw_access()` copies data between kernel buffers and an IOAS backing range.

## Control Flow

PFN movement is driven by interval trees tracking which indices are held by accesses and which are held by domains. `pfn_reader` walks the combined access/domain spans: it prefers xarray PFNs, then domain PFNs, then pins from the original source. Batches are then mapped into domains with `batch_to_domain()` or copied to callers.

When filling domains, the code locks `pages->mutex`, reads PFNs in batches, maps each batch into one or all domains, updates pin accounting only after successful work, and unwinds by unmapping/unpinning partial progress. When unmapping, it must unmap before unpinning for DMA safety and may read ahead to avoid splitting a contiguous IOMMU mapping incorrectly.

Access paths populate `pinned_pfns` for requested ranges, insert an access interval, and later remove the interval and unpin only pages no longer held by another access or domain. Dmabuf paths dynamically attach to the global iommufd device, pin the buffer, ask VFIO PCI or selftest code for a physical vector, and unmap tracked domains if the dmabuf invalidates mappings.

## Dependencies

The file depends on `double_span.h`, `io_pagetable.h`, page pinning APIs, memfd folio pinning, IOMMU map/unmap/iova_to_phys APIs, dma-buf reservation/attachment APIs, VFIO PCI dmabuf symbol lookup, xarray, interval trees, kthreads/mm switching, highmem mapping, and selftest fault injection hooks.

## Integration Points

IOAS mapping calls from `ioas.c` eventually allocate `iopt_pages` here and fill domains. HWPT/device attach code uses domain fill/unfill helpers. Access APIs used by drivers and by `viommu.c` HW queue pinning depend on `iopt_area_add_access()` and `iopt_pages_rw_access()`. VFIO compatibility relies on small-page mapping behavior when large pages are disabled. Selftest dmabuf mapping is integrated through `iommufd_test_dma_buf_iommufd_map()`.

## Risks

This is a high-risk file because it combines DMA safety, page pin lifetime, large-page mapping boundaries, memlock accounting, xarray state, and multiple backing sources. Critical invariants include unmap-before-unpin, no failed destroy paths, correct `npinned`/`last_npinned` accounting, no stale dmabuf domain tracking after revoke, and correct handling of partial-page IOVA offsets. Error paths must leave domains and xarrays unchanged or fully unwound.

## Test/Build Signals

Important signals include iommufd selftests for map/unmap, access pinning, access RW, refcount checks, dirty tracking, dmabuf map/revoke, and fault injection via `fail_iommufd` and `iommufd_test_memory_limit`. Lockdep should cover dmabuf reservation-vs-pages mutex ordering. Build coverage is sensitive to CONFIG options for DMA shared buffers, VFIO PCI dmabuf, and IOMMUFD_TEST.
