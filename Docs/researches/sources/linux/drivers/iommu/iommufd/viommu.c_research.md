# Research: sources/linux/drivers/iommu/iommufd/viommu.c

## Purpose

`viommu.c` implements iommufd virtual-IOMMU object management. It allocates/destroys vIOMMUs, associates physical devices with vIOMMU virtual device IDs, and allocates hardware queues whose backing guest memory is pinned through internal iommufd access objects.

## Important APIs/Data Structures

- `iommufd_viommu_destroy()` calls driver `viommu->ops->destroy()`, drops the parent HWPT reference, and destroys the vdevice xarray.
- `iommufd_viommu_alloc_ioctl()` validates device and nesting-parent HWPT, queries `dev_iommu_ops()` for vIOMMU sizing/init callbacks, allocates a driver-sized `IOMMUFD_OBJ_VIOMMU`, initializes event queue/list state, and calls `ops->viommu_init()`.
- `iommufd_vdevice_alloc_ioctl()` binds an `iommufd_device` to a `viommu` and virtual ID, optionally using driver-sized vdevice storage and `vdevice_init()`.
- `iommufd_vdevice_abort()` and `iommufd_vdevice_destroy()` unwind vdevice state under the device group lock.
- `iommufd_hw_queue_alloc_ioctl()` allocates a driver-sized `IOMMUFD_OBJ_HW_QUEUE`, pins queue memory, and invokes `viommu->ops->hw_queue_init_phys()`.
- `iommufd_hw_queue_alloc_phys()` creates an internal access object, attaches it to the nesting parent IOAS, pins the guest queue IOVA range, verifies physical contiguity, and returns the base physical address.

## Control Flow

vIOMMU allocation starts from a bound device and a paging HWPT that must be marked as a nesting parent. The device's IOMMU ops supply a type-specific object size and initialization callback. After core fields are initialized, driver init fills `viommu->ops`; successful ioctl response leaves finalization to the `_ucmd` object path.

vdevice allocation obtains both vIOMMU and device objects, verifies they belong to the same physical IOMMU device, serializes on the IOMMU group lock, rejects devices already bound to a vdevice, inserts the virtual ID into `viommu->vdevs`, and finalizes only after optional driver initialization and userspace response.

HW queue allocation validates type/length/range overflow, pins the queue's nesting-parent IOVA through internal access, checks all pages are physically contiguous, then passes the physical address to the driver. Destroy paths call driver destroy hooks first and then unpin/detach/destroy access state.

## Dependencies

The file depends on `iommufd_private.h`, IOMMU device ops for vIOMMU/HW queue callbacks, object lifetime helpers from `main.c`, device/group structures, internal access APIs, page pinning through access operations, and xarray/refcount locking.

## Integration Points

`main.c` dispatches `IOMMU_VIOMMU_ALLOC`, `IOMMU_VDEVICE_ALLOC`, and `IOMMU_HW_QUEUE_ALLOC` here and registers destructors in the object ops table. Selftest mock IOMMU ops implement the vIOMMU and HW queue callbacks used to validate these paths. Event queue code can attach vIOMMU event queues to objects created here.

## Risks

Risks center on reference ownership between vIOMMU, HWPT, device, vdevice, and HW queue objects. The vdevice path relies on the group lock and `idev->destroying`/`idev->vdev` state to avoid use-after-free during device teardown. HW queue physical mode is security-sensitive: queue memory must remain pinned while hardware can access it, and contiguity validation must match the physical address passed to the driver. Error paths must unwind xarray entries and references exactly once.

## Test/Build Signals

Build coverage requires IOMMU driver ops definitions that include vIOMMU callbacks. Runtime signals include selftest vIOMMU allocation, mmap loopback, vdevice virtual ID lookup, vIOMMU event triggering, cache invalidation, HW queue allocation/dependency tests, and object destruction under device teardown.
