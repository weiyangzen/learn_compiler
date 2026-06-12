# Research: sources/linux/drivers/vfio/iommufd.c

## Purpose
This file provides VFIO integration helpers for IOMMUFD, covering compat IOAS attachment, physical device bind/attach/detach, PASID attachment, and emulated access objects.

## Important APIs and Data Structures
Exported helpers include `vfio_iommufd_device_ictx()`, `vfio_iommufd_get_dev_id()`, `vfio_iommufd_physical_bind()`, physical unbind/attach/detach including PASID variants, and emulated bind/unbind/attach/detach. It uses `struct iommufd_device`, `struct iommufd_access`, `struct vfio_device`, and `iommufd_access_ops vfio_user_ops`.

## Control Flow
For group compat, the file obtains the compat IOAS ID and attaches it through device ops. Physical bind creates an iommufd device for `vdev->dev`, stores it, and initializes PASID tracking. Attach either attaches or replaces the default IOAS; unbind detaches all PASIDs and the default attachment before unbinding. Emulated bind creates an access object that calls back to the VFIO driver on unmap.

## Dependencies
It imports the `IOMMUFD` and `IOMMUFD_VFIO` namespaces and depends on IOMMUFD device/access APIs, VFIO core locking, IDA PASID tracking, and optional driver `dma_unmap` callbacks.

## Integration Points
Bus drivers place these helpers in `vfio_device_ops` for standard physical devices. Mdev-like or emulated devices can use the emulated helpers when they need VFIO pin/DMA read-write semantics rather than direct physical attachment.

## Risks
All attach/unbind functions expect the VFIO device set lock to be held. PASID tracking must stay synchronized with iommufd detach operations. No-IOMMU devices bypass bind/attach in compat paths, which must remain permission-checked by callers.

## Test and Build Signals
Signals include namespace import resolution, cdev bind returning device IDs, physical attach/replace/detach, PASID attach/detach, emulated access unmap callbacks, and compat IOAS behavior for group users.
