# Research: sources/linux/drivers/vfio/group.c

## Purpose
This file implements the traditional VFIO group device ABI at `/dev/vfio/$group_id`, group lifecycle, group-to-container/IOMMUFD association, device-fd creation from a group, and group registration for VFIO devices.

## Important APIs and Data Structures
It manages `struct vfio_group` instances through a global group list, IDA, class, and char-device region. Public helpers include `vfio_device_set_group()`, `vfio_device_remove_group()`, group register/unregister hooks, `vfio_file_iommu_group()`, `vfio_file_is_group()`, `vfio_file_has_dev()`, and KVM/container coordination helpers.

## Control Flow
Group open validates the group, permission, and direct-cdev exclusion. Group ioctls set/unset a legacy container or IOMMUFD compat context, report group status, and create anonymous VFIO device fds by matching a user-provided device name. Device fd open locks the group and device set, obtains KVM state, opens the VFIO device, attaches IOMMUFD compat IOAS if needed, then grants access.

## Dependencies
Dependencies include VFIO core internals from `vfio.h`, IOMMU groups and DMA ownership, IOMMUFD compat APIs, anon inode file creation, cdev/device classes, and optional no-IOMMU support.

## Integration Points
`container.c` supplies legacy container attach/use/unuse. `iommufd.c` supplies compat IOAS attach. `device_cdev.c` uses group block/unblock counters to prevent simultaneous cdev and group opens. Bus drivers call VFIO group registration through core APIs.

## Risks
Group state has several mutually exclusive modes: no IOMMU, legacy container, IOMMUFD compat, open group fd, and direct cdev opens. Lock ordering across `group_lock`, `dev_set->lock`, and global group lock must remain stable. No-IOMMU paths require `CAP_SYS_RAWIO` and taint behavior is handled during group allocation.

## Test and Build Signals
Signals include `/dev/vfio/$group` creation/removal, group status flags, container and IOMMUFD set/unset, device fd acquisition, group/cdev exclusion, device unregister cleanup, and SPAPR-only `vfio_file_iommu_group()` behavior.
