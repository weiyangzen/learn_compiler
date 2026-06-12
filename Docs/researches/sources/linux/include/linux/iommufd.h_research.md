# Research: sources/linux/include/linux/iommufd.h

## Purpose
This header defines the kernel-facing IOMMUFD interface used to bind devices to an iommufd context, manage userspace-visible IOMMU objects, provide access windows, and support virtual IOMMU, virtual devices, event queues, and hardware queues for nested translation use cases.

## Important APIs/Data Structures
`enum iommufd_object_type` enumerates object IDs such as device, paging/nested HWPT, IOAS, access, fault, vIOMMU, vDEVICE, vEVENTQ, and hardware queue. `struct iommufd_object` is the base ID object with `wait_cnt`, `users`, type, and id. `struct iommufd_viommu`, `iommufd_vdevice`, and `iommufd_hw_queue` model virtualized IOMMU objects. `struct iommufd_viommu_ops` provides destroy, nested-domain allocation, cache invalidation, vdevice initialization, HW queue sizing, and physical HW queue initialization callbacks.

## Control Flow
Kernel users bind a physical device with `iommufd_device_bind()`, attach or replace a page table with PASID-aware APIs, and detach/unbind at teardown. Access objects are created, attached to an IOAS, used for page pinning or read/write, then detached and destroyed. vIOMMU users allocate driver-sized structures, initialize virtual devices/HW queues, report events, and register mmapable MMIO regions through helper wrappers.

## Dependencies
The header depends on error helpers, errno, `linux/iommu.h`, refcounts, types, xarrays, and iommufd UAPI definitions. `CONFIG_IOMMUFD` and `CONFIG_IOMMUFD_DRIVER_CORE` gate real declarations versus `-EOPNOTSUPP` stubs.

## Integration Points
IOMMU drivers, VFIO compatibility flows, virtual machine monitors through kernel interfaces, and nested translation code use this header. It is tied to `iommu.h` user-data structures and UAPI enum types for vIOMMU, hardware queue, and event queue data.

## Risks
Object lifetime is guarded by separate user and wait counts; failing to establish dependencies can allow teardown races. Driver-defined wrapper structures must use the provided `*_STRUCT_SIZE` macros to verify embedded core object layout. Access APIs may pin pages and must be balanced. Disabled configs return unsupported errors and sometimes omit function declarations such as fd lookup.

## Test/Build Signals
Build with `CONFIG_IOMMUFD`, `CONFIG_IOMMUFD_DRIVER_CORE`, and disabled variants. Runtime tests should exercise bind/attach/replace/detach, access pin/unpin and rw, VFIO compatibility IOAS paths, vIOMMU cache invalidation, vdevice lookup, HW queue dependencies, mmap allocation/destruction, and unsupported stubs.
