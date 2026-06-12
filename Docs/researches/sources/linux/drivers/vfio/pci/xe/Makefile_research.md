# Research: sources/linux/drivers/vfio/pci/xe/Makefile

## Purpose

This Makefile builds the Intel Xe VFIO PCI variant module when `CONFIG_XE_VFIO_PCI` is enabled.

## Important APIs and Data Structures

- `obj-$(CONFIG_XE_VFIO_PCI) += xe-vfio-pci.o` declares the module target.
- `xe-vfio-pci-y := main.o` composes the module from the local `main.o` object.

## Control Flow

Kbuild includes or omits the module based on the Kconfig symbol. There is no runtime control flow in this file.

## Dependencies

The file depends on the `CONFIG_XE_VFIO_PCI` symbol from `xe/Kconfig` and on Kbuild composite-object rules. The compiled `main.o` is expected to depend on VFIO PCI core and Xe migration support.

## Integration Points

The output module is the loadable unit for the Xe-specific VFIO PCI variant. Its build is tied to the `DRM_XE`, `PCI_IOV`, and `VFIO_PCI_CORE` dependency chain declared in Kconfig.

## Risks

Because only `main.o` is listed, any future split of Xe VFIO functionality into additional files must update this Makefile or produce unresolved symbols. The module name must remain consistent with driver naming and module alias expectations elsewhere in the subsystem.

## Test and Build Signals

Build with `CONFIG_XE_VFIO_PCI=m` and verify that `xe-vfio-pci.o` links from `main.o`. A disabled config should omit the module entirely.
