# Research: sources/linux/drivers/vfio/Makefile

## Purpose
This Makefile maps VFIO Kconfig symbols to the core object, optional core components, IOMMU backends, and bus subdirectories.

## Important APIs and Data Structures
The aggregate object is `vfio.o`. Its conditional members are `device_cdev.o`, `group.o`, `iommufd.o`, `container.o`, `virqfd.o`, and `debugfs.o`. Separate objects/subdirectories include type1/SPAPR IOMMU backends, PCI, platform, mdev, fsl-mc, and CDX.

## Control Flow
When `CONFIG_VFIO` is enabled, Kbuild creates `vfio.o` from `vfio_main.o` plus configured optional files. Other config symbols add modules or descend into subdirectories.

## Dependencies
Dependencies are encoded by Kconfig symbols such as `CONFIG_VFIO_DEVICE_CDEV`, `CONFIG_VFIO_GROUP`, `CONFIG_IOMMUFD`, `CONFIG_VFIO_CONTAINER`, and bus-specific symbols.

## Integration Points
This file is the build-time integration between the VFIO framework configuration and the implementation files researched in this group, especially `container.c`, `group.c`, `device_cdev.c`, `iommufd.c`, and `debugfs.c`.

## Risks
Incorrect object gating can expose incomplete ABI combinations or omit required glue. Since `iommufd.o` is tied to `CONFIG_IOMMUFD`, users of cdev or compat paths must ensure the Kconfig dependencies select it correctly.

## Test and Build Signals
Build signals are object membership in `vfio.o`, subdirectory traversal under selected bus configs, and clean builds across legacy container-only, IOMMUFD+cdev, debugfs, and bus variant configurations.
