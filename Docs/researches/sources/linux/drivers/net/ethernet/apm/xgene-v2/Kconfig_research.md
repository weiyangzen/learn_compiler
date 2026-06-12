# Research: sources/linux/drivers/net/ethernet/apm/xgene-v2/Kconfig

## Purpose
- This Kconfig file defines the selectable APM X-Gene SoC Ethernet v2 driver option.
- Its help text identifies the v2 hardware as an on-chip Ethernet interface using linked-list DMA descriptors.

## Important APIs/Data Structures
- Defines `NET_XGENE_V2` as a tristate symbol named `APM X-Gene SoC Ethernet-v2 Driver`.
- The help text documents the module name `xgene-enet-v2`.

## Control Flow
- When the symbol is set to built-in or module, Kbuild enters the v2 Makefile and links the driver objects.
- The driver can also be exposed in compile-test builds through the dependency expression.

## Dependencies
- Depends on `ARCH_XGENE || COMPILE_TEST`.
- The source code itself uses PHYLIB and MDIO APIs, but this Kconfig file does not explicitly select them.

## Integration Points
- Feeds `CONFIG_NET_XGENE_V2` to the parent APM Makefile and the v2 subdirectory Makefile.
- Provides the user-facing configuration text for the v2 platform driver registered as `xgene-enet-v2`.

## Risks
- Missing explicit `select PHYLIB` or MDIO-related dependencies can make compile-test coverage reveal unmet symbol dependencies if surrounding configs do not provide them.
- The Kconfig/module name uses hyphens while C symbols use `xge_`, so build and runtime naming must be kept mentally distinct.

## Test/Build Signals
- Configuration signal is successful selection of `CONFIG_NET_XGENE_V2=m` or `=y` on X-Gene or compile-test builds.
- Build signal is generation of the `xgene-enet-v2` module or built-in object from the v2 Makefile.
