# Research: sources/linux/drivers/ipack/carriers/Kconfig

## Purpose
This file defines the configuration option for the TEWS TPCI-200 IndustryPack carrier board driver.

## Important APIs/data structures
The key symbol is `BOARD_TPCI200`, a tristate option depending on `IPACK_BUS` and `PCI`. It selects no helper symbols directly and defaults to disabled.

## Control flow
When `IPACK_BUS` is enabled by the parent Kconfig and PCI support is available, users can choose the TPCI-200 carrier driver as built-in or module. The selected value feeds the carrier Makefile.

## Dependencies
Direct dependencies are the IndustryPack bus core and PCI. The underlying driver also relies on MMIO and IPack core APIs, but those are represented through `IPACK_BUS` and PCI availability.

## Integration points
`CONFIG_BOARD_TPCI200` controls compilation of `tpci200.o` in `drivers/ipack/carriers/Makefile`. The resulting driver registers a PCI driver and an IndustryPack bus instance.

## Risks
The symbol does not add extra compile-test coverage or select support libraries, so buildability depends on the parent bus and PCI dependency being sufficient. Leaving default `n` means hardware support is opt-in.

## Test/build signals
Setting `CONFIG_BOARD_TPCI200=m` should produce `tpci200.ko`; setting it to `y` should link `tpci200.o` into the kernel image when the bus core and PCI are enabled.
