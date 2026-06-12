# Research: sources/linux/drivers/net/ethernet/apm/xgene/Kconfig

## Purpose
- This Kconfig file defines the original APM X-Gene SoC Ethernet driver option.
- It describes support for the on-chip Ethernet interface on APM X-Gene SoCs and the module name `xgene_enet`.

## Important APIs/Data Structures
- Defines `NET_XGENE` as a tristate symbol named `APM X-Gene SoC Ethernet Driver`.
- Selects `PHYLIB`, `MDIO_XGENE`, and `GPIOLIB`.

## Control Flow
- When `NET_XGENE` is enabled, the parent APM Makefile descends into `xgene/` and the child Makefile links the driver objects.
- The `COMPILE_TEST` alternative allows build coverage outside real X-Gene hardware architectures.

## Dependencies
- Depends on `ARCH_XGENE || COMPILE_TEST`.
- Selects dependencies required by the implementation's PHY, MDIO, and GPIO paths.

## Integration Points
- Feeds the parent Makefile and child Makefile with the symbol that controls `xgene-enet.o`.
- Makes the original driver visible to kernel configuration tools under the APM Ethernet vendor directory.

## Risks
- Selected dependencies increase the build surface; changes in PHYLIB, MDIO_XGENE, or GPIOLIB APIs can affect compile-test results.
- The user-facing help text is broad, while actual runtime support depends on firmware match data and PHY mode handling in `xgene_enet_main.c`.

## Test/Build Signals
- Configuration signal is successful `CONFIG_NET_XGENE=m` or `=y` selection.
- Build signal is successful creation of the `xgene_enet` module or built-in driver.
