# Research: sources/linux/drivers/iommu/iommufd/io_pagetable.h

## Purpose
This header defines the core data structures and helper interfaces for IOMMUFD IO page tables. It describes how IOVA areas, allowed/reserved regions, page backing objects, access intervals, and domain mappings relate to each other.

## Important APIs and Data Structures
- `struct iopt_area`: interval-tree node for a mapped IOVA range, with backing pages, storage domain, page offset, permissions, access counters, and lock counters.
- `struct iopt_allowed` and `struct iopt_reserved`: interval-tree nodes for allowed and reserved IOVA policy.
- `struct iopt_pages`: shared backing-page object for user VA, file, or dmabuf memory; includes refcount, pin accounting, source task/mm/user, pinned PFN xarray, access interval tree, and domain interval tree.
- `struct iopt_pages_dmabuf` and `struct iopt_pages_dmabuf_track`: dmabuf backing and per-domain tracking.
- Contiguous area iterator: `struct iopt_area_contig_iter`, `iopt_for_each_contig_area()`.
- Page APIs: `iopt_alloc_user_pages()`, `iopt_alloc_file_pages()`, `iopt_alloc_dmabuf_pages()`, `iopt_put_pages()`, xarray fill/unfill helpers, access add/remove, and read/write access.

## Control Flow
Inline helpers translate between IOVA ranges, page indexes, byte offsets, and interval-tree positions. The generated iterator helpers find the first and next `area`, `allowed`, or `reserved` node under `iopt->iova_rwsem`. `iopt_area_start_byte()` maps an IOVA back to an offset within the backing `iopt_pages`, including the starting page index and subpage offset. The public declarations are implemented across `io_pagetable.c` and page/domain helper files outside this work item.

## Dependencies
The header depends on DMA-BUF, interval trees, krefs, mutexes, xarrays, `struct iommu_domain`, and `iommufd_private.h` for `struct io_pagetable` and IOMMUFD context types. It also depends on page-size and IOMMU permission constants from the kernel.

## Integration Points
`io_pagetable.c` uses the declarations for mapping, unmapping, domain fill, dirty tracking, and reserved-region enforcement. `device.c` uses area iterators and access APIs to implement pin/unpin/read/write. HWPT and IOAS code use page-table APIs to synchronize software IOAS state with hardware domains.

## Risks
The locking comments are part of the contract: `iova_rwsem` protects area interval nodes, `iopt_pages::mutex` protects page-domain interval nodes, and `pages::mutex` protects access counts. Misusing `page_offset`, page indexes, or byte conversions can corrupt mappings. Dmabuf revocation must be checked under `pages->mutex`. Access and domain interval trees share `iopt_area` state, so lifetime bugs can affect both CPU access and hardware mappings.

## Test and Build Signals
Build signals include successful inclusion by both page-table and device code and correct prototypes for page helper implementations. Runtime signals include correct contiguous-area iteration, page index conversion, access pin tracking, dmabuf revocation behavior, and refcounted release of shared `iopt_pages`.
