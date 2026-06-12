# Research: sources/linux/drivers/vfio/pci/ism/Makefile

## Purpose
This Makefile builds the IBM ISM VFIO PCI variant driver.

## Important APIs and Data Structures
It emits `ism-vfio-pci.o`, composed from `main.o`, when `CONFIG_ISM_VFIO_PCI` is enabled.

## Control Flow
Kbuild includes the variant as module or built-in according to the tristate symbol.

## Dependencies
The controlling symbol depends on s390 and selects vfio-pci-core.

## Integration Points
The object is pulled in by the parent VFIO PCI Makefile and registers its own PCI driver for IBM ISM devices.

## Risks
There is only one implementation object, so any source split must update this Makefile. It should remain gated by the architecture-specific Kconfig.

## Test and Build Signals
Expected signals are successful `ism-vfio-pci.o` build on s390 configurations and no build outside `CONFIG_ISM_VFIO_PCI`.
