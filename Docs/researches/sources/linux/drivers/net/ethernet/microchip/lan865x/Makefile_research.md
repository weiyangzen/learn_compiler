# Research: sources/linux/drivers/net/ethernet/microchip/lan865x/Makefile

## Purpose
This Makefile connects the LAN865x source file to the kernel build system.

## Important APIs/Data Structures
The sole build rule is `obj-$(CONFIG_LAN865X) += lan865x.o`, mapping the Kconfig symbol to the compiled object.

## Control Flow
The kernel build evaluates `CONFIG_LAN865X`. If the symbol is disabled, no object is built. If it is built-in or modular, `lan865x.c` is compiled into `lan865x.o` and linked according to the symbol state.

## Dependencies
It depends on `CONFIG_LAN865X`, which is defined in the local Kconfig. Source-level dependencies such as SPI, PHYLIB, and OA-TC6 are handled through Kconfig and include resolution.

## Integration Points
The object becomes part of the Microchip Ethernet driver directory build and registers the SPI driver implemented by `lan865x.c`.

## Risks
There are no composite objects or conditional subfeatures here, so any future file split must update this Makefile. Missing Kconfig selection will silently omit the driver.

## Test/Build Signals
A configured build with `CONFIG_LAN865X=m` should compile one module object from `lan865x.c`; with `CONFIG_LAN865X=n`, this directory contributes no LAN865x object.
