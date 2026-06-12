# Research: sources/linux/drivers/net/ethernet/sgi/Makefile

## Purpose
This Makefile maps SGI Ethernet Kconfig symbols to object files. It is the build glue for the SGI O2 MACE and IOC3 Ethernet drivers.

## Important APIs/Data Structures
The important build targets are `obj-$(CONFIG_SGI_O2MACE_ETH) += meth.o` and `obj-$(CONFIG_SGI_IOC3_ETH) += ioc3-eth.o`.

## Control Flow
Kbuild includes `meth.o` when O2 MACE support is enabled and `ioc3-eth.o` when IOC3 Ethernet support is enabled. There is no additional ordering or composite-object logic.

## Dependencies
The Makefile depends on the Kconfig symbols from `sgi/Kconfig` and on the corresponding C files existing in the same directory.

## Integration Points
It integrates the SGI drivers into the larger Ethernet drivers build. The selected objects export platform-driver module registration through their C files.

## Risks
Because each symbol maps directly to one object, missing Kconfig dependencies would surface as compile failures in the driver source rather than being handled here.

## Test/Build Signals
Build signals are straightforward: enabling `CONFIG_SGI_O2MACE_ETH` should compile `meth.o`, and enabling `CONFIG_SGI_IOC3_ETH` should compile `ioc3-eth.o`.
