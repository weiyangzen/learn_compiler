# Research: sources/linux/drivers/net/ethernet/spacemit/Kconfig

## Purpose
This Kconfig file introduces the SpacemiT Ethernet vendor menu and the K1 EMAC driver option.

## Important APIs/Data Structures
The exported configuration symbols are `NET_VENDOR_SPACEMIT` and `SPACEMIT_K1_EMAC`. `NET_VENDOR_SPACEMIT` gates display of SpacemiT Ethernet drivers and defaults to enabled on `ARCH_SPACEMIT` or `COMPILE_TEST`. `SPACEMIT_K1_EMAC` is a tristate driver symbol.

## Control Flow
When the vendor symbol is enabled, Kconfig exposes `SPACEMIT_K1_EMAC`. The driver depends on `ARCH_SPACEMIT || COMPILE_TEST`, `MFD_SYSCON`, and `OF`, defaults to module on SpacemiT architectures, and selects `PHYLIB`.

## Dependencies
The build-time dependencies mirror `k1_emac.c`: OF device probing, syscon/regmap control, and phylib. The architecture dependency keeps the driver visible for native SpacemiT builds while allowing compile-test coverage elsewhere.

## Integration Points
`SPACEMIT_K1_EMAC` feeds the local Makefile, which builds `k1_emac.o`. The vendor symbol must be reachable from the parent Ethernet Kconfig for the option to appear in menuconfig.

## Risks
The symbol selects only `PHYLIB`; other subsystems used by the driver, such as clocks, reset controls, runtime PM, DMA mapping, and MDIO helpers, are expected from broader kernel dependencies. Missing parent menu inclusion would hide the option even though this file is correct.

## Test/Build Signals
Configuration tests should cover `ARCH_SPACEMIT=y` defaulting the driver to module, `COMPILE_TEST=y` making it selectable on other architectures, and builds with `MFD_SYSCON`, `OF`, and `PHYLIB` available.
