# Research: sources/linux/drivers/pci/controller/plda/Makefile

## Purpose
This Makefile maps PLDA PCIe controller Kconfig symbols to compiled object files.

## Important APIs/Data Structures
The build rules are `obj-$(CONFIG_PCIE_PLDA_HOST) += pcie-plda-host.o`, `obj-$(CONFIG_PCIE_MICROCHIP_HOST) += pcie-microchip-host.o`, and `obj-$(CONFIG_PCIE_STARFIVE_HOST) += pcie-starfive.o`. There are no runtime data structures.

## Control Flow
Kbuild expands each `obj-$()` assignment according to the selected Kconfig value. Built-in selections contribute objects to the kernel image, module selections build the concrete drivers as modules where allowed, and the hidden common object is included when selected by a concrete driver.

## Dependencies
This file depends on symbols defined in the sibling `Kconfig`. It assumes the referenced source objects exist in the same directory.

## Integration Points
The Makefile integrates the PLDA subdirectory into the Linux PCI controller build. It provides the build-side counterpart to the PLDA Kconfig menu, ensuring common host support and SoC-specific drivers are compiled under the correct symbols.

## Risks
If a Kconfig symbol selects `PCIE_PLDA_HOST` without requiring the corresponding common source dependencies, link failures can occur. Adding a new PLDA driver requires updating both Kconfig and this Makefile. Object names must remain synchronized with source filenames.

## Test/Build Signals
Build validation is straightforward: enable each symbol and verify the expected `.o` or `.ko` target is produced. `make drivers/pci/controller/plda/` or an architecture build with Microchip/StarFive configs should catch missing object or symbol references.
