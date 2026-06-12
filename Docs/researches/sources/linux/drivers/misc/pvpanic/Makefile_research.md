# Research: sources/linux/drivers/misc/pvpanic/Makefile

## Purpose
Builds pvpanic transport modules and includes the common pvpanic core in each selected transport.

## Important APIs/Data Structures
Uses `obj-$(CONFIG_PVPANIC_MMIO)` and `obj-$(CONFIG_PVPANIC_PCI)` assignments. MMIO builds `pvpanic.o pvpanic-mmio.o`; PCI builds `pvpanic.o pvpanic-pci.o`.

## Control Flow
Kbuild includes object files according to the selected configuration symbols. The common core is compiled into the selected transport build path.

## Dependencies
Depends on Kbuild and the Kconfig symbols defined in `Kconfig`.

## Integration Points
Connects the common event/sysfs implementation in `pvpanic.c` with either `pvpanic-mmio.c` or `pvpanic-pci.c`.

## Risks
When both transports are modular, common `pvpanic.o` inclusion must be handled by Kbuild without duplicate symbol conflicts. Configuration combinations should be validated.

## Test/Build Signals
Expected build outputs include the common core with each enabled transport. Compile tests should cover MMIO-only, PCI-only, and both enabled.
