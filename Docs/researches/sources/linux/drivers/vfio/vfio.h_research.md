# Research: sources/linux/drivers/vfio/vfio.h

## Purpose
This header is the internal VFIO core contract shared across VFIO implementation files and bus/IOMMU helpers. It declares core device-file state, group/container abstractions, IOMMU driver callbacks, virqfd state, and optional stubs for build configurations.

## Important APIs/data structures
`struct vfio_device_file` binds an open VFIO device FD to a `struct vfio_device`, optional group, KVM pointer, device id, and iommufd context. `enum vfio_group_type` distinguishes physical IOMMU-backed groups, emulated IOMMU groups, and unsafe no-IOMMU groups. Under `CONFIG_VFIO_GROUP`, `struct vfio_group` stores the group device, cdev, iommu group pointer, container, device list, KVM/iommufd state, locks, and counters. `struct vfio_iommu_driver_ops` defines the legacy container IOMMU driver interface: open, release, ioctl, attach/detach group, page pin/unpin, device registration, DMA read/write, and domain lookup. The header also declares virqfd helpers and VFIO core helper APIs.

## Control flow
The header controls compilation paths with `CONFIG_VFIO_NOIOMMU`, `CONFIG_VFIO_GROUP`, and `CONFIG_VFIO_CONTAINER`. When group or container support is absent, inline stubs preserve callers while returning conservative defaults such as `-EOPNOTSUPP`, `false`, or no-op behavior. Runtime control flow is implemented by the C files that call these declarations.

## Dependencies
The header depends on Linux file, device, cdev, module, KVM forward declarations, iommufd forward declarations, and public `linux/vfio.h` UAPI definitions.

## Integration points
`vfio_main.c`, `virqfd.c`, `vfio_iommu_type1.c`, `vfio_iommu_spapr_tce.c`, group/container code, and bus drivers include this file to share internal interfaces. IOMMU modules register `struct vfio_iommu_driver_ops`; device code uses `vfio_device_file`; IRQ code uses virqfd declarations.

## Risks
Because this is an internal header, changes can break many VFIO build combinations. Stub behavior must match callers' expectations when group/container support is disabled. Group type semantics are security-sensitive, especially `VFIO_NO_IOMMU`, which allows unmediated DMA only under explicit unsafe configuration.

## Test/build signals
Build signals include successful compilation with combinations of `CONFIG_VFIO_GROUP`, `CONFIG_VFIO_CONTAINER`, `CONFIG_VFIO_NOIOMMU`, and iommufd support. Runtime signals include correct registration of IOMMU drivers, valid VFIO file recognition, and expected group/container behavior for physical, emulated, and no-IOMMU devices.
