# Research: sources/linux/drivers/misc/uacce/uacce.c

## Purpose
`uacce.c` implements the User-space Accelerator Framework. It registers accelerator devices as character devices, manages per-file hardware queues, optionally binds queues to an IOMMU SVA PASID, exposes device capabilities through sysfs, and forwards mmap/ioctl/poll operations to provider drivers.

## Important APIs/Data Structures
Global state includes `uacce_devt`, `uacce_class`, and an allocating XArray `uacce_xa`. The main exported APIs are `uacce_alloc()`, `uacce_register()`, and `uacce_remove()`. Runtime objects are `struct uacce_device`, `struct uacce_queue`, and `struct uacce_qfile_region`; provider callbacks come from `struct uacce_ops`.

## Control Flow
Subsystem init registers the class and allocates a char-device major. Provider drivers allocate a `uacce_device`, which receives a device id, cdev devt, sysfs groups, parent, and ops; registration adds the cdev/device. Opening `/dev/<name-id>` allocates a queue, binds SVA if requested, calls provider `get_queue()`, initializes waitqueue/mutex state, and links the queue. Ioctl starts/stops queues or delegates provider commands. Mmap validates a UACCE region offset, calls provider mmap for MMIO/DUS regions, records the mapping, and prevents mremap. Poll delegates readiness to `is_q_updated()`. Release stops and puts the queue, unbinds SVA, unlinks, and frees it. Remove disables all open queues, unmaps user mappings, deletes the cdev, erases the XArray entry, nulls ops/parent, and drops the device reference.

## Dependencies
The framework depends on char devices, device classes, XArray allocation, IOMMU SVA APIs, PASIDs, mmap VM operations, poll waitqueues, sysfs attributes, and provider-defined UACCE interfaces from `<linux/uacce.h>`.

## Integration Points
Provider drivers register devices with UACCE and supply callbacks for queue allocation, start/stop, mmap, ioctl, availability, queue update checks, and optional isolation controls. User space interacts through the generated char device, ioctls from the UAPI header, mmap offsets for queue regions, poll, and sysfs attributes such as `api`, `flags`, `algorithms`, region sizes, and isolation controls.

## Risks
Locking intentionally uses `uacce->mutex` for ioctl to avoid mmap-lock inversion, while mmap uses `q->mutex`; provider callbacks must respect that contract. Removal leaves open file descriptors alive with queues marked zombie and ops/parent set to `NULL`, so all paths must validate queue state. SVA binding can fail or return an invalid PASID. Mmap allows only one mapping per region and uses `unmap_mapping_range()` on remove to block stale user mappings.

## Test/Build Signals
Build requires `IOMMU_API`, char-device, sysfs, and mmap support. Runtime validation should cover class and major registration, provider alloc/register/remove, sysfs visibility based on ops and region sizes, open with and without SVA, start/stop ioctls, provider ioctl delegation, duplicate mmap rejection, poll readiness, remove while fds are open, and clean SVA unbind on release/remove.
