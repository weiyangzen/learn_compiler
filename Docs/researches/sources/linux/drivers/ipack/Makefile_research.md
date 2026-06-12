# Research: sources/linux/drivers/ipack/Makefile

## Purpose
This Makefile wires the IndustryPack bus core and its subdirectories into the kernel build.

## Important APIs/data structures
The central build rule is `obj-$(CONFIG_IPACK_BUS) += ipack.o`. The unconditional `obj-y += devices/` and `obj-y += carriers/` descend into subdirectories so their own Kconfig-controlled objects can be considered.

## Control flow
During kbuild traversal, the top-level IPack directory always visits `devices/` and `carriers/`, but only compiles `ipack.o` when `CONFIG_IPACK_BUS` is enabled. Subdirectory Makefiles decide whether `ipoctal.o` and `tpci200.o` are included.

## Dependencies
The build logic depends on Kconfig symbols from `drivers/ipack/Kconfig`, `drivers/ipack/carriers/Kconfig`, and `drivers/ipack/devices/Kconfig`.

## Integration points
This file connects `ipack.c` to `CONFIG_IPACK_BUS` and delegates extension drivers to their subdirectories. It is the build counterpart to the top-level IPack Kconfig menu.

## Risks
The subdirectories are always traversed, so their Makefiles must correctly guard every object with appropriate Kconfig symbols. If a device or carrier driver is enabled without the bus core, link or dependency failures would indicate a Kconfig problem rather than this Makefile.

## Test/build signals
Expected build signals are `ipack.o` for `CONFIG_IPACK_BUS`, `carriers/tpci200.o` for `CONFIG_BOARD_TPCI200`, and `devices/ipoctal.o` for `CONFIG_SERIAL_IPOCTAL`.
