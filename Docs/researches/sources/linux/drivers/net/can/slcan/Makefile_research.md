# Research: sources/linux/drivers/net/can/slcan/Makefile

## Purpose
This Makefile describes how the serial line CAN driver is built when `CONFIG_CAN_SLCAN` is enabled.

## Important APIs/data structures
The build target is `slcan.o`. Its component objects are `slcan-core.o` and `slcan-ethtool.o`, which are linked together as one module or built-in object depending on Kconfig selection.

## Control flow
There is no runtime control flow. Kbuild expands `obj-$(CONFIG_CAN_SLCAN) += slcan.o`, then resolves `slcan-objs` to include the core line-discipline/netdev implementation and ethtool private flag implementation.

## Dependencies
It depends on the parent CAN driver Kbuild tree and a `CONFIG_CAN_SLCAN` symbol defined outside this file. The component source files depend on TTY, netdevice, SocketCAN, and ethtool APIs.

## Integration points
This file is the build integration point connecting slcan's split implementation files into a single driver object. The module name determines `KBUILD_MODNAME`, which is used by the line discipline name in the core file.

## Risks
Omitting either object would break exported local symbols: `slcan-core.c` references `slcan_ethtool_ops`, and `slcan-ethtool.c` calls helpers implemented by the core. Adding more object files must preserve symbol visibility and init/exit ownership.

## Test/build signals
The primary signal is successful compilation and linking of `slcan.o` under `CONFIG_CAN_SLCAN=m` or built-in configuration. Modpost should resolve `slcan_ethtool_ops` and the core helper references.
