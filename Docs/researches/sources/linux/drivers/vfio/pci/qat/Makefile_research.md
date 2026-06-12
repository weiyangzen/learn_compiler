# Research: sources/linux/drivers/vfio/pci/qat/Makefile

## Purpose
This Makefile adds the Intel QAT VFIO PCI driver to Kbuild.

## Important APIs/Data Structures
- `obj-$(CONFIG_QAT_VFIO_PCI) += qat_vfio_pci.o`
- `qat_vfio_pci-y := main.o`

## Control Flow
When `CONFIG_QAT_VFIO_PCI` is enabled, Kbuild compiles `main.c` into the `qat_vfio_pci` module or built-in object.

## Dependencies
It depends on the Kconfig symbol and the single `main.c` implementation file.

## Integration Points
This file is the build hook between the VFIO PCI QAT directory and the kernel module named by the PCI driver.

## Risks
The object list must be updated if the QAT VFIO implementation is split across more files. Otherwise new code would not be linked.

## Test/Build Signals
A modular build should produce `qat_vfio_pci.ko`; a built-in build should include `drivers/vfio/pci/qat/main.o` in the final image when the symbol is enabled.
