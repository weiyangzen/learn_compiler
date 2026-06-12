# Research: sources/linux/include/linux/vfio.h

## Purpose
Defines the core VFIO in-kernel device interface for secure userspace device assignment. It covers VFIO device registration, open/close/ioctl/mmap callbacks, IOMMUFD binding, migration, dirty logging, IRQfd support, page pinning, and user-visible file validation helpers.

## Important APIs/Data Structures
Key types are `vfio_device_set`, `vfio_device`, `vfio_device_ops`, `vfio_migration_ops`, `vfio_log_ops`, `vfio_info_cap`, and `virqfd`. APIs allocate/register/unregister devices, assign device sets, bind to IOMMUFD or groups, validate device features and precopy ioctls, pin/unpin or DMA-read/write pages, manage info capabilities, validate IRQ sets, and enable/disable virqfd injection.

## Control Flow
A bus driver allocates a VFIO device with ops, initializes static migration/log/debug properties, registers it, and services userspace opens through VFIO core dispatch. Userspace ioctls trigger driver ops for regions, features, migration state, dirty logging, mmap, and IRQ setup. Teardown unregisters the device and releases references after open users drain.

## Dependencies
Includes IOMMU, mm, workqueue, poll, cdev, VFIO uapi, IOVA bitmap, and uaccess. It depends on IOMMUFD, VFIO group support, KVM integration, eventfd, workqueues, and the device model depending on configuration.

## Integration Points
Used by bus-specific VFIO drivers such as PCI, platform, mediated, and emulated devices. It integrates with userspace VMMs, KVM, IOMMU containers or IOMMUFD, migration frameworks, dirty logging, and IRQfd event injection.

## Risks
Security depends on correct IOMMU binding, page pinning limits, and file validation. Device set locking must serialize open/close across related devices. Migration and dirty logging callbacks must handle invalid state transitions. Optional IOMMUFD/group/cdev paths create many configuration-dependent branches.

## Test/Build Signals
Build signals include VFIO core with group, cdev, and IOMMUFD combinations. Runtime tests should cover device registration, group and cdev opens, IOMMUFD attach/detach, region mmap/read/write, feature ioctl validation, DMA pin/unpin, IRQfd, migration state transitions, and hot-unplug.
