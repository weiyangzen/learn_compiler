# Research: sources/linux/drivers/vfio/pci/pds/Makefile

## Purpose
This Makefile defines the object composition of the PDS VFIO PCI driver.

## Important APIs/Data Structures
- `obj-$(CONFIG_PDS_VFIO_PCI) += pds-vfio-pci.o`
- `pds-vfio-pci-y` includes `cmds.o`, `dirty.o`, `lm.o`, `pci_drv.o`, and `vfio_dev.o`.

## Control Flow
Kbuild links the command transport, dirty logging, live migration file handling, PCI driver, and VFIO device ops into one module or built-in driver when `CONFIG_PDS_VFIO_PCI` is enabled.

## Dependencies
The file depends on the sibling Kconfig symbol and the five listed implementation files.

## Integration Points
The object list mirrors the internal driver layering: `pci_drv.c` registers the PCI driver, `vfio_dev.c` publishes VFIO ops, `lm.c` and `dirty.c` implement VFIO migration/log ops, and `cmds.c` talks to PDS firmware.

## Risks
Adding a new implementation file without updating this list leaves code unbuilt. Removing or reordering objects is normally low risk for linking but can expose missing declarations if headers are incomplete.

## Test/Build Signals
A successful build with `CONFIG_PDS_VFIO_PCI=m` should produce `pds-vfio-pci.ko` containing all five object files.
