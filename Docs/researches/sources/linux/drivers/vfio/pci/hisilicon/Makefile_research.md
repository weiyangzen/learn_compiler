# Research: sources/linux/drivers/vfio/pci/hisilicon/Makefile

## Purpose
This Makefile builds the HiSilicon ACC VFIO PCI variant driver.

## Important APIs and Data Structures
It emits `hisi-acc-vfio-pci.o`, composed from `hisi_acc_vfio_pci.o`, when `CONFIG_HISI_ACC_VFIO_PCI` is enabled.

## Control Flow
Kbuild includes the object as built-in or module based on the tristate value.

## Dependencies
The controlling symbol comes from the local Kconfig and selects `VFIO_PCI_CORE`; the C file also depends on HiSilicon QM and accelerator driver symbols.

## Integration Points
This Makefile links the variant PCI driver into the vfio-pci variant directory selected by the parent PCI Makefile.

## Risks
There is currently a single implementation object. If migration or debug support is split later, the aggregate list must be updated.

## Test and Build Signals
The direct signal is production of `hisi-acc-vfio-pci.o` and successful linking against vfio-pci-core and HiSilicon accelerator helpers.
