# Research: sources/linux/drivers/net/can/esd/Makefile

## Purpose
Kbuild recipe for the esd 402 PCI CAN driver using the ESDACC controller.

## Important APIs/data structures
`esd_402_pci-objs := esdacc.o esd_402_pci-core.o` links the shared ESDACC core logic and PCI card wrapper into one module. `obj-$(CONFIG_CAN_ESD_402_PCI)` controls inclusion.

## Control flow
There is no runtime flow. Kbuild performs object aggregation based on the Kconfig symbol.

## Dependencies
It depends on `CONFIG_CAN_ESD_402_PCI` and the two source files in the ESD directory.

## Integration points
The PCI wrapper consumes functions declared in `esdacc.h` and implemented in `esdacc.c`; this Makefile keeps them in the same final module.

## Risks
Splitting the objects incorrectly would break internal symbol resolution between the shared core and PCI wrapper. The module name is tied to Kconfig help and user expectations.

## Test/build signals
Successful build should produce `esd_402_pci` with both `esdacc.o` and `esd_402_pci-core.o` linked.
