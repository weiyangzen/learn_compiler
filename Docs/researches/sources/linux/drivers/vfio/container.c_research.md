# Research: sources/linux/drivers/vfio/container.c

## Purpose
This file implements the legacy VFIO container device `/dev/vfio/vfio`, IOMMU driver registration, group attachment, and container-mediated DMA helper operations.

## Important APIs and Data Structures
`struct vfio_container` tracks refs, attached groups, the selected IOMMU driver, private IOMMU data, and no-IOMMU mode. It exports `vfio_register_iommu_driver()`, `vfio_unregister_iommu_driver()`, container attach/detach helpers, page pin/unpin, DMA read/write, and container init/cleanup.

## Control Flow
Opening `/dev/vfio/vfio` allocates a container. `VFIO_CHECK_EXTENSION` queries either all registered IOMMU drivers or the selected driver. `VFIO_SET_IOMMU` requires at least one attached group, opens a compatible IOMMU backend, attaches all groups, and records the driver. Detaching the last group releases IOMMU data and drops the module reference.

## Dependencies
It depends on miscdevice registration, IOMMU group ownership APIs, capability checks, VFIO internal group structures from `vfio.h`, and optional `CONFIG_VFIO_NOIOMMU`.

## Integration Points
`group.c` calls container attach/detach and use/unuse operations for the legacy group ABI. IOMMU backend modules register through this file and receive group attach, detach, pin, unpin, and DMA callbacks.

## Risks
Container/group/device close ordering is complex and protected by krefs and `group_lock`. Real IOMMU and no-IOMMU groups cannot mix. No-IOMMU requires `CAP_SYS_RAWIO` and is intentionally unsafe. Failed multi-group attach must unwind in reverse.

## Test and Build Signals
Signals include misc device registration, IOMMU backend registration, extension probing, successful `SET_IOMMU`, group attach/detach transitions, last-group release deprivileging the container, and no-IOMMU permission behavior.
