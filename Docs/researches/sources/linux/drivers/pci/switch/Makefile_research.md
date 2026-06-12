# Research: sources/linux/drivers/pci/switch/Makefile

## Purpose
This Makefile connects the Switchtec PCI switch management driver to the kernel build based on Kconfig selection.

## Important APIs and Data Structures
- `obj-$(CONFIG_PCI_SW_SWITCHTEC) += switchtec.o` maps the tristate Kconfig symbol to the object file.

## Control Flow
There is no runtime control flow. Kbuild expands the conditional object list: built-in when `CONFIG_PCI_SW_SWITCHTEC=y`, module when `m`, and omitted when unset.

## Dependencies
It depends directly on the `PCI_SW_SWITCHTEC` Kconfig symbol defined in the same directory's Kconfig.

## Integration Points
This file is the build-system integration for `switchtec.c`. It determines whether the PCI driver registration and module init/exit code are linked into the kernel or built as a loadable module.

## Risks
The Makefile is minimal; the main risk is symbol/object mismatch. If the object name changes or Kconfig symbol is renamed without updating this file, the driver silently stops building.

## Test/Build Signals
Build logs should show `switchtec.o` when `CONFIG_PCI_SW_SWITCHTEC` is enabled. A module build should produce a Switchtec module corresponding to this object.
