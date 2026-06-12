# Research: sources/linux/drivers/iommu/iommufd/io_pagetable.c

## Purpose
This file implements the IOMMUFD software IO page table. It tracks IOVA-to-page backing ranges, allocates IOVA holes, maps user/file/dmabuf pages into one or more IOMMU domains, unmaps ranges, manages allowed/reserved IOVA regions, supports dirty tracking, handles large-page alignment policy, and registers in-kernel access users.

## Important APIs and Data Structures
- `struct iopt_pages_list`: temporary map/get list binding `iopt_pages`, `iopt_area`, start byte, and length.
- `iopt_area_contig_init()` / `iopt_area_contig_next()`: contiguous-area iterator used by access and dirty paths.
- Mapping APIs: `iopt_map_user_pages()`, `iopt_map_file_pages()`, `iopt_map_pages()`, `iopt_get_pages()`.
- Unmapping APIs: `iopt_unmap_iova()`, `iopt_unmap_all()`, `iopt_cut_iova()`.
- Domain APIs: `iopt_table_add_domain()`, `iopt_table_remove_domain()`.
- Policy APIs: `iopt_set_allow_iova()`, `iopt_reserve_iova()`, `iopt_remove_reserved_iova()`, `iopt_table_enforce_dev_resv_regions()`, `iopt_enable_large_pages()`, `iopt_disable_large_pages()`.
- Dirty APIs: `iopt_set_dirty_tracking()`, `iopt_read_and_clear_dirty_data()`.

## Control Flow
Mapping allocates an `iopt_pages` object for user memory, file, or dmabuf, then reserves IOVA ranges by inserting `iopt_area` nodes with `pages == NULL` under the write side of `iova_rwsem`. With domains locked, each area is filled into all attached domains. Only after successful fill are `area->pages` pointers published, making the mapping visible as complete.

Automatic IOVA allocation scans allowed ranges and holes across reserved and mapped interval trees using the double-span iterator. Unmapping requires the requested range to fully cover existing areas rather than splitting them, blocks new access with `prevent_access`, notifies access users to unpin, unmaps domains, removes interval nodes, and releases page references. Domain addition reserves out-of-aperture IOVA ranges, validates alignment, fills all existing areas into the new domain, and tracks domains in an xarray; removal unmaps and reassigns storage-domain ownership as needed.

## Dependencies
The file depends on interval trees, xarrays, IOMMU domain map/unmap and dirty ops, DMA-BUF support, file and user page allocation helpers declared in `io_pagetable.h`, the double-span iterator, and IOMMU reserved-region APIs from `iommu.c`. It relies on `iommufd_access_notify_unmap()` from `device.c`.

## Integration Points
IOAS code owns `struct io_pagetable` instances and calls these APIs for userspace map/unmap ioctls. `hw_pagetable.c` adds/removes IOMMU domains from IOAS-backed HWPTs. `device.c` enforces device reserved regions during attach and registers access objects. Dirty tracking commands from HWPT ioctl paths call into this file.

## Risks
Lock ordering is critical: `domains_rwsem`, `iova_rwsem`, and `pages->mutex` protect different views, and `NULL` `area->pages` indicates in-progress setup/teardown. Unmap can return `-EBUSY` if userspace races maps/unmaps or access users do not release pins. Alignment changes caused by domain page sizes or access users can reject existing mappings. Splitting is limited and disallowed for dmabuf, active accesses, or large-page-sensitive mappings.

## Test and Build Signals
Build signals include interval-tree span iterator and dirty ops integration. Runtime/selftest signals include auto IOVA allocation avoiding reservations, mapping user/file/dmabuf ranges, adding/removing domains after mappings exist, unmap notifications to access users, dirty bitmap read/clear behavior, large-page enable/disable behavior, and reserved region enforcement for attached devices.
