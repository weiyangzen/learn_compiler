# Research: sources/linux/drivers/vfio/device_cdev.c

## Purpose
This file implements the VFIO device cdev path under `/dev/vfio/devices/vfioX`, where userspace opens a device directly and binds it to an iommufd before access is granted.

## Important APIs and Data Structures
It initializes device cdevs with `vfio_init_device_cdev()` and exports open/bind/unbind/attach/detach helpers for `struct vfio_device_file`. Key ioctls process `vfio_device_bind_iommufd`, `vfio_device_attach_iommufd_pt`, and `vfio_device_detach_iommufd_pt`.

## Control Flow
Opening the cdev obtains a VFIO registration reference and allocates a device file, but does not grant access. `BIND_IOMMUFD` blocks legacy group opens, validates optional token UUIDs, obtains an iommufd context, opens the device, returns the device ID, and publishes `access_granted`. Attach/detach ioctls call physical or PASID-aware device ops under the device set lock.

## Dependencies
Dependencies include VFIO core file operations, IOMMUFD context APIs, cdev allocation, token matching callbacks, and optional PASID attach/detach operations.

## Integration Points
`group.c` is coordinated through `vfio_device_block_group()` and `vfio_device_unblock_group()` so direct cdev access and group fd access do not conflict. `iommufd.c` provides standard bind/attach callbacks used by bus drivers.

## Risks
Access must remain blocked until bind/open completes. Error paths must drop KVM, iommufd, and group-block references. PASID flags require driver support or return `-EOPNOTSUPP`. Copy-to-user failure after attach must detach.

## Test and Build Signals
Signals include cdev major allocation, successful direct open with no access, bind returning a device ID, rejection of group-backed files, token validation behavior, attach/replace/detach PT operations, and unbind on close.
