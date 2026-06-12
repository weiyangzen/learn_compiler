# Research: sources/linux/drivers/vfio/vfio_main.c

## Purpose
This file is the VFIO core device implementation. It manages VFIO device allocation, registration, cdev/device file operations, open/close lifetime, migration feature ioctls, capability buffer helpers, generic IRQ-set validation, page pin/unpin and DMA read/write forwarding, module initialization, and integration with groups, containers, iommufd, KVM, and debugfs.

## Important APIs/data structures
The file owns global `vfio` state for device IDs and the private pseudo filesystem, plus `vfio_device_set_xa` for shared device sets. Important functions include `_vfio_alloc_device()`, `vfio_register_group_dev()`, `vfio_register_emulated_iommu_dev()`, `vfio_unregister_group_dev()`, `vfio_df_open()`, `vfio_df_close()`, `vfio_mig_get_next_state()`, `vfio_info_cap_add()`, `vfio_set_irqs_validate_and_prepare()`, `vfio_pin_pages()`, `vfio_unpin_pages()`, and `vfio_dma_rw()`. The file defines `vfio_device_fops` for device FDs.

## Control flow
Device allocation assigns an ID, creates a pseudo-fs inode, calls driver init, and initializes a class device. Registration checks iommufd-capable ops, assigns a device set, creates the VFIO device name, binds the device to a group type, validates cache-coherent IOMMU requirements, adds the device, starts registration refcounting, and initializes group/debugfs state. Unregister blocks new opens, removes the device, drops the registration ref, optionally calls the driver request callback while waiting for open users to close, and tears down debugfs/group state.

Device FD ioctls first handle iommufd bind, require granted access, resume runtime PM, handle cdev-only attach/detach ioctls, then dispatch VFIO device features, region info, or driver-specific ioctls. Read, write, and mmap are simple access checks followed by driver ops. Migration feature handling reports supported flags, computes legal FSM steps, sets/gets device state, returns migration data FDs, handles data size, and routes DMA logging start/stop/report. Module init brings up groups, virqfd, class devices, cdev support, and debugfs; cleanup reverses it.

## Dependencies
The core depends on Linux device/cdev/fs infrastructure, xarray/IDA, VFIO group/container code, iommufd integration, KVM symbols when enabled, runtime PM, interval trees and IOVA bitmaps for DMA logging, virqfd, and public VFIO UAPI definitions.

## Integration points
All VFIO bus drivers register devices through this file. VFIO group and cdev user paths both end at `vfio_device_file` operations here. IOMMU backends are reached through group/container or iommufd helpers. Migration-capable drivers plug in through `device->mig_ops`, while device-specific ioctls and region info go through `device->ops`.

## Risks
Lifetime and locking are central risks: registration refs, device-set locks, group locks, module refs, runtime PM, and KVM refs must stay balanced. Migration FSM changes affect all migration-capable drivers. Device access gating via `access_granted` protects cdev/group setup ordering. Unsafe no-IOMMU mode is explicitly dangerous and taints the kernel. Page pin and DMA read/write helpers must dispatch correctly between legacy container and iommufd paths.

## Test/build signals
Build signals include successful VFIO core init with group, virqfd, cdev, debugfs, and optional iommufd configurations. Runtime signals include `/sys/class/vfio-dev/vfioX` creation, valid VFIO device FD ioctls, clean register/unregister while users hold FDs, migration feature state transitions for capable devices, correct region capability chains, IRQ validation errors for malformed inputs, and balanced pin/unpin behavior.
