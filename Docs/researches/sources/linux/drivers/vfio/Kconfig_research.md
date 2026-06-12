# Research: sources/linux/drivers/vfio/Kconfig

## Purpose
This Kconfig file defines the top-level VFIO framework options and includes bus-specific VFIO configuration menus.

## Important APIs and Data Structures
It declares `VFIO`, `VFIO_DEVICE_CDEV`, `VFIO_GROUP`, `VFIO_CONTAINER`, `VFIO_IOMMU_TYPE1`, `VFIO_IOMMU_SPAPR_TCE`, `VFIO_NOIOMMU`, `VFIO_VIRQFD`, and `VFIO_DEBUGFS`. These symbols shape which C files in `drivers/vfio` are compiled.

## Control Flow
Configuration starts with `menuconfig VFIO`, selects base dependencies such as `IOMMU_API` and `INTERVAL_TREE`, and conditionally selects group, cdev, or container support based on IOMMUFD and SPAPR constraints. Nested options then expose legacy containers, no-IOMMU mode, virqfd, debugfs, and included PCI/platform/mdev/fsl-mc/CDX menus.

## Dependencies
Dependencies include `IOMMUFD`, `SPAPR_TCE_IOMMU`, `MMU`, architecture gates for type1 IOMMU, `DEBUG_FS`, and the bus Kconfigs sourced at the end.

## Integration Points
The symbols drive `drivers/vfio/Makefile` object selection and determine which user ABI surfaces exist: `/dev/vfio/vfio`, `/dev/vfio/$group_id`, and `/dev/vfio/devices/vfioX`.

## Risks
Misconfigured combinations change userspace ABI availability. `VFIO_NOIOMMU` is explicitly non-secure and taints the kernel through runtime use. Disabling `VFIO_CONTAINER` forces IOMMUFD-based mappings.

## Test and Build Signals
Expected signals are correct menu visibility, object inclusion matching selected symbols, and successful builds for legacy group/container, cdev/IOMMUFD, debugfs, and bus-specific combinations.
