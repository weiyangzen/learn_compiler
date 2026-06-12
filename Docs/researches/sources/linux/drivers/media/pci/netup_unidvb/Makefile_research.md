# Research: sources/linux/drivers/media/pci/netup_unidvb/Makefile

## Purpose
`netup_unidvb/Makefile` defines the object composition for the NetUP UniDVB driver.

## Important APIs/Data Structures
It lists component objects in `netup-unidvb-y` and links the aggregate `netup-unidvb.o` under `obj-$(CONFIG_DVB_NETUP_UNIDVB)`.

## Control Flow
There is no runtime flow. Kbuild compiles core, I2C, CI, and SPI support files into one driver when the Kconfig symbol is enabled.

## Dependencies
It depends on the Kbuild system and the `CONFIG_DVB_NETUP_UNIDVB` symbol.

## Integration Points
The aggregation supports the shared declarations in `netup_unidvb.h`, letting core IRQ/probe code call helper modules for I2C, SPI, and CI.

## Risks
Object-list drift can leave declared functions undefined or omit a functional block from the driver.

## Test/Build Signals
A successful kernel/module build with no unresolved `netup_*` symbols is the primary signal.
