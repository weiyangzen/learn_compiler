# Research: sources/linux/drivers/net/can/mscan/Makefile

## Purpose
This Makefile builds the Freescale MSCAN MPC5xxx driver module from the generic MSCAN core and MPC5xxx platform glue.

## Important APIs/data structures
The key kbuild variables are `obj-$(CONFIG_CAN_MPC5XXX) += mscan-mpc5xxx.o` and `mscan-mpc5xxx-objs := mscan.o mpc5xxx_can.o`. The composite object name controls the module name documented in Kconfig.

## Control flow
When `CONFIG_CAN_MPC5XXX` is enabled, kbuild compiles `mscan.c` and `mpc5xxx_can.c`, links them into `mscan-mpc5xxx.o`, and then either links it built-in or emits `mscan-mpc5xxx.ko`.

## Dependencies
The build depends on Kconfig limiting the driver to supported PowerPC SoCs. `mpc5xxx_can.c` calls exported functions from `mscan.c` such as `alloc_mscandev()`, `register_mscandev()`, and `unregister_mscandev()`, which is why both files are in one composite object.

## Integration points
The parent CAN Makefile includes this directory when MSCAN support is configured. The composite module registers the platform driver from `mpc5xxx_can.c` while using netdevice operations from `mscan.c`.

## Risks
Removing either object from the composite breaks linkage or probe. Renaming the composite object would change the module name expected by users and Kconfig help text.

## Test/build signals
With `CONFIG_CAN_MPC5XXX=m`, the build should produce `mscan-mpc5xxx.ko`; with built-in configuration, both component objects should link without unresolved MSCAN helper symbols.
