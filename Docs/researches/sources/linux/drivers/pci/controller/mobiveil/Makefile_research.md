# Research: sources/linux/drivers/pci/controller/mobiveil/Makefile

## Purpose
This Makefile maps Mobiveil PCIe Kconfig symbols to the source objects built into the kernel. It is the build integration point for the common core, host layer, generic platform driver, and Layerscape Gen4 driver.

## Important APIs and Data Structures
The file contains four object rules: `pcie-mobiveil.o` for `CONFIG_PCIE_MOBIVEIL`, `pcie-mobiveil-host.o` for `CONFIG_PCIE_MOBIVEIL_HOST`, `pcie-mobiveil-plat.o` for `CONFIG_PCIE_MOBIVEIL_PLAT`, and `pcie-layerscape-gen4.o` for `CONFIG_PCIE_LAYERSCAPE_GEN4`.

## Control Flow
There is no runtime control flow. Kbuild evaluates the `obj-$(CONFIG_...)` assignments and includes only objects whose configuration symbols are enabled.

## Dependencies
The Makefile depends on Kconfig to select compatible symbol combinations. `pcie-mobiveil-host.o` expects common declarations and helpers from `pcie-mobiveil.o`, while platform drivers expect the host layer to be present through Kconfig selection.

## Integration Points
This file integrates with the parent PCI controller Makefile and the Mobiveil Kconfig fragment. It also encodes the layering: common CSR/window helpers, host services, then platform wrappers.

## Risks
If a platform symbol is enabled without the common or host objects, unresolved symbols such as `mobiveil_pcie_host_probe()` or `mobiveil_host_init()` would result. The current Makefile relies on Kconfig selection to prevent that.

## Test and Build Signals
Build signals are direct: enabling each Mobiveil configuration should compile the matching object. A full build with `CONFIG_PCIE_LAYERSCAPE_GEN4` or `CONFIG_PCIE_MOBIVEIL_PLAT` should include the common and host objects as prerequisites.
