# Research: sources/linux/drivers/vfio/pci/pds/Kconfig

## Purpose
This Kconfig file defines the AMD/Pensando PDS VFIO PCI driver option.

## Important APIs/Data Structures
- `config PDS_VFIO_PCI` is a tristate option.
- It depends on `PDS_CORE` and `PCI_IOV`.
- It selects `VFIO_PCI_CORE` and `IOMMUFD_DRIVER`.

## Control Flow
When enabled, the PDS VFIO module is included in the build and gains the generic VFIO PCI core and IOMMUFD driver support needed by its VFIO device ops.

## Dependencies
The option requires the PDS core driver and SR-IOV support because the implementation targets PDS virtual functions and talks to the PF/core admin queue.

## Integration Points
This symbol controls the sibling Makefile's `pds-vfio-pci.o` target. The help text points readers to PDS VFIO PCI driver documentation.

## Risks
If enabled without a compatible PDS core stack, the driver cannot register as a PDS client. The Kconfig dependencies are the first guard against that invalid build/runtime pairing.

## Test/Build Signals
Build validation is enabling `CONFIG_PDS_VFIO_PCI` and confirming the multi-object `pds-vfio-pci` driver compiles with VFIO PCI core and IOMMUFD symbols available.
