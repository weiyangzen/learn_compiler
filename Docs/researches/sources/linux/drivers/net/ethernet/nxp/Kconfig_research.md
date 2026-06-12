# Research: sources/linux/drivers/net/ethernet/nxp/Kconfig

## Purpose
This Kconfig fragment exposes the NXP LPC Ethernet MAC driver option for LPC devices.

## Important APIs/data structures
`config LPC_ENET` is a tristate symbol named "NXP ethernet MAC on LPC devices". It depends on `ARCH_LPC32XX || COMPILE_TEST`, selects `PHYLIB`, and selects `CRC32`. The help text states that the driver supports the Ethernet MAC included on some NXP LPC devices and can be built in or as a module.

## Control flow
Kconfig makes `LPC_ENET` visible on LPC32xx platforms and for compile-test builds. Enabling it causes the matching Makefile rule to compile `lpc_eth.o`.

## Dependencies
The architecture dependency keeps the driver tied to LPC32xx hardware while still allowing cross-architecture build coverage through `COMPILE_TEST`. `PHYLIB` is selected for PHY integration, and `CRC32` is selected for multicast/filtering or hashing support expected by the driver implementation.

## Integration points
The symbol is consumed by `drivers/net/ethernet/nxp/Makefile` through `obj-$(CONFIG_LPC_ENET) += lpc_eth.o`. It integrates the NXP LPC Ethernet MAC into the kernel's Ethernet vendor driver configuration.

## Risks
Because this fragment only defines the concrete driver symbol and no surrounding vendor menu gate, parent Kconfig placement determines how users find it. The `COMPILE_TEST` path broadens build coverage but may not validate runtime-only LPC32xx assumptions. Selecting helper libraries here means dependency changes in the C driver should be reflected in this symbol or compile failures will appear only in certain configurations.

## Test/build signals
Expected signals are visibility on `ARCH_LPC32XX`, visibility under `COMPILE_TEST`, automatic selection of `PHYLIB` and `CRC32`, successful built-in builds with `CONFIG_LPC_ENET=y`, and successful module builds with `CONFIG_LPC_ENET=m` producing the LPC Ethernet driver module.
