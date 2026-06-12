# Research: sources/linux/arch/mips/pci/Makefile

## Purpose
Defines which MIPS PCI support objects are built for each platform or feature configuration. It is the build-time index that ties host-controller drivers, config-space ops files, fixup files, and Octeon MSI support into the arch-specific PCI subtree.

## Important APIs/Data Structures
The important interface is Kbuild syntax: `obj-y` and `obj-$(CONFIG_...)` assignments. The file groups generic core objects (`pci.o`, `pci-legacy.o`, `pci-generic.o`) and then conditionally adds host-controller backends, board fixups, and MSI support objects.

## Control Flow
There is no runtime control flow. Build selection is purely declarative: if a given `CONFIG_*` symbol is enabled, the corresponding object files are compiled and linked into the MIPS kernel image. The Makefile also shows coupling, for example BCM63xx builds its PCI driver, fixups, and config ops together, while Octeon MSI is gated by both `CONFIG_CAVIUM_OCTEON_SOC` and `CONFIG_PCI_MSI`.

## Dependencies
Depends on the Kbuild system and platform Kconfig symbols. Indirect dependencies are all source files referenced on the right-hand side of the object lists.

## Integration Points
This file is the integration map for the entire `arch/mips/pci` subtree. It decides which fixup implementations satisfy `pcibios_map_irq` and `pcibios_plat_dev_init`, which low-level `pci_ops` backend is available, and which host-controller probe/init code is linked for each SoC or board.

## Risks
Build wiring mistakes here can silently select the wrong backend combination or omit required support files. Because many platforms provide identically named entry points like `pcibios_map_irq`, the conditional object composition has to stay mutually compatible with Kconfig choices.

## Test/Build Signals
The main signal is successful compilation and linkage under the relevant MIPS defconfigs. Configuration coverage matters more than runtime tests here: each platform symbol should pull in exactly the expected mix of host controller, ops, and fixup objects without symbol clashes.
