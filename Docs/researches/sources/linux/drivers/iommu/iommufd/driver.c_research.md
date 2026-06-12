# Research: sources/linux/drivers/iommu/iommufd/driver.c

## Purpose
This file contains IOMMUFD helper code shared with drivers and built through the driver-core IOMMUFD object. It exports object dependency helpers, mmap offset allocation for driver-owned MMIO, vIOMMU/vdevice lookup helpers, virtual event reporting, and software MSI mapping support.

## Important APIs and Data Structures
- `_iommufd_object_depend()` / `_iommufd_object_undepend()`: same-type object dependency refcount helpers.
- `_iommufd_alloc_mmap()` / `_iommufd_destroy_mmap()`: allocate and destroy file-context mmap offsets backed by `struct iommufd_mmap`.
- `iommufd_vdevice_to_device()`, `iommufd_viommu_find_dev()`, `iommufd_viommu_get_vdev_id()`: vIOMMU/vdevice lookup helpers.
- `iommufd_viommu_report_event()`: queues vIOMMU events into matching vEVENTQ objects.
- `iommufd_sw_msi_get_map()`, `iommufd_sw_msi_install()`, `iommufd_sw_msi()`: software MSI IOVA allocation and installation, conditional on `CONFIG_IRQ_MSI_IOMMU`.

## Control Flow
Dependency helpers validate same-type non-self objects and adjust `obj.users`. Mmap allocation validates page alignment, allocates an `iommufd_mmap`, reserves a maple-tree range in the context, and returns an offset suitable for userspace `mmap()`. vIOMMU event reporting finds a queue by type under the vIOMMU event queue rwsem, appends a flex-array event under the queue spinlock, or updates the lost-event header if full or allocation fails.

Software MSI handling is called from the IOMMU core MSI path. It finds the IOMMUFD attach handle for the device group, uses the group software-MSI reserved range, allocates or reuses a context-wide MSI physical-to-IOVA map, maps the MSI page into the HWPT domain if not already present, records group requirements, and updates the MSI descriptor with the IOVA.

## Dependencies
The file depends on `iommufd_private.h`, IOMMU core attach handles, maple tree storage in `iommufd_ctx`, vIOMMU/vdevice structures, event queue helpers from `eventq.c`, and MSI/IOMMU support when `CONFIG_IRQ_MSI_IOMMU` is enabled.

## Integration Points
Drivers import exported symbols from the `IOMMUFD` and `IOMMUFD_INTERNAL` namespaces. The IOMMU core calls `iommufd_sw_msi()` when an IOMMUFD-backed domain handles MSI translation. vIOMMU implementations call `iommufd_viommu_report_event()` from interrupt or event paths to deliver data to userspace queues.

## Risks
Dependency helpers only support same-type objects and reject self-dependency to avoid deadlocks. Mmap offsets must remain page-aligned and correctly tied to owners. vEVENTQ overflow intentionally reports lost events, so queue depth sizing matters. MSI mapping assumes the input address page is safe to map and that callers hold group mutex synchronization for attach-handle lifetime.

## Test and Build Signals
Build signals include namespace exports and optional MSI compilation. Runtime signals include successful driver mmap setup/teardown, vdevice lookup by virtual ID, userspace receipt of vIOMMU events or lost-event markers, and MSI descriptors being rewritten to IOVA when IOMMUFD domains own software MSI mappings.
