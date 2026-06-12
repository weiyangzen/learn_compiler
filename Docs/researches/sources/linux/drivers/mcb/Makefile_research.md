# Research: sources/linux/drivers/mcb/Makefile

## Purpose
This Makefile maps MCB Kconfig symbols to kernel objects and composes the core MCB module from its implementation files.

## Important APIs/Data Structures
`obj-$(CONFIG_MCB) += mcb.o` builds the core module. `mcb-y` includes `mcb-core.o` and `mcb-parse.o`. `obj-$(CONFIG_MCB_PCI)` and `obj-$(CONFIG_MCB_LPC)` build the two carrier modules.

## Control Flow
Kbuild first decides whether `mcb.o` is built from `CONFIG_MCB`. When active, the aggregate module links the core bus code and Chameleon descriptor parser. Carrier modules are independent objects selected by their own symbols, but their Kconfig placement ensures they only appear when the core is available.

## Dependencies
The file depends on symbol definitions from `drivers/mcb/Kconfig` and on the source files `mcb-core.c`, `mcb-parse.c`, `mcb-pci.c`, and `mcb-lpc.c`.

## Integration Points
The core object exports the `MCB` namespace symbols consumed by `mcb-pci.o` and `mcb-lpc.o`. Link grouping matters because `mcb-core.o` provides the bus registration and exported helper API, while `mcb-parse.o` provides `chameleon_parse_cells()`.

## Risks
Carrier modules import namespace `MCB`; if `mcb.o` is not built or loaded, carrier probing cannot resolve the core API. The Makefile is small, so most risk is configuration mismatch rather than ordering complexity.

## Test/Build Signals
Build with `CONFIG_MCB=m`, `CONFIG_MCB_PCI=m`, and `CONFIG_MCB_LPC=m` should produce three modules. Built-in configurations should link `mcb-core.o` and `mcb-parse.o` into the aggregate before carrier init paths run.
