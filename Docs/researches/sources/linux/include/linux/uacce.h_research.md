# Research: sources/linux/include/linux/uacce.h

## Purpose
This header declares the User-space Access to Accelerator Framework device, queue, operation, and registration interfaces.

## Important APIs/data structures
- `struct uacce_qfile_region` describes mmap regions exposed by a queue.
- `struct uacce_ops` defines accelerator callbacks for instance availability, queue acquire/release, start/stop, queue update checks, mmap, ioctl, and isolation threshold state.
- `struct uacce_interface` provides name, flags, operations, and ioctl command mask for registration.
- `struct uacce_queue` tracks a queue's device, list node, regions, mutex, state, PASID, IOMMU SVA handle, file mapping, and private data.
- `struct uacce_device` stores interface metadata, parent/device/cdev objects, queue list, mutex, isolation state, and private data.
- APIs include `uacce_alloc()`, `uacce_register()`, and `uacce_remove()`, with stubs under disabled `CONFIG_UACCE`.

## Control flow
Accelerator drivers allocate a UACCE device, supply interface metadata and ops, register the character device, then userspace opens queues, maps regions, issues ioctls, starts/stops queues, and releases them. Removal tears down the device and queues.

## Dependencies
The header includes cdev support and UAPI UACCE definitions. It depends on device, mutex, list, IOMMU SVA, address-space, and configuration support from surrounding kernel headers.

## Integration points
It integrates accelerator drivers, character devices, userspace queue management, IOMMU shared virtual addressing, mmap/ioctl paths, and device isolation controls.

## Risks
Queue lifetime and device removal must be synchronized with userspace file operations. PASID/IOMMU state is security-sensitive. Disabled UACCE builds return `ERR_PTR(-ENODEV)` or no-op registration, so callers must check errors.

## Test/build signals
Signals include builds with and without `CONFIG_UACCE`, successful device registration, queue lifecycle operations, mmap/ioctl behavior, SVA cleanup, isolation threshold reads/writes, and removal under active users.
