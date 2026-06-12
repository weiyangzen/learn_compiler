# Research: sources/linux/drivers/net/ethernet/actions/Kconfig

## Purpose
This file defines configuration for Actions Semi Ethernet devices, currently the Owl EMAC driver for S500 and S900 SoCs.

## Important APIs/Data Structures
- `NET_VENDOR_ACTIONS` is a boolean vendor gate depending on `ARCH_ACTIONS || COMPILE_TEST` and defaulting to `ARCH_ACTIONS`.
- `OWL_EMAC` is a tristate driver option for the Actions Semi Owl Ethernet MAC.
- `OWL_EMAC` selects `PHYLIB`.

## Control Flow
When the top-level Ethernet menu sources this file, the vendor gate determines whether the Owl EMAC prompt is visible. If `OWL_EMAC` is enabled, the matching Makefile builds `owl-emac.o`.

## Dependencies
The visible vendor menu depends on an Actions architecture build or compile testing. The driver depends on PHY library support through `select PHYLIB`, while its C source additionally uses platform, device tree, clocks, reset, DMA, NAPI, and MDIO APIs.

## Integration Points
This Kconfig file is sourced by `drivers/net/ethernet/Kconfig` and consumed by `drivers/net/ethernet/actions/Makefile`. Its `OWL_EMAC` symbol controls compilation of `sources/linux/drivers/net/ethernet/actions/owl-emac.c`.

## Risks
The Kconfig only selects `PHYLIB`; if the C file gains additional mandatory framework dependencies, this file must be updated. The driver prompt can be hidden on non-Actions architectures unless `COMPILE_TEST` is active.

## Test/Build Signals
Expected signals are a visible "Actions Semi devices" menu on `ARCH_ACTIONS` or compile-test builds, a visible Owl EMAC tristate under that menu, and `owl-emac.o` built when `CONFIG_OWL_EMAC=y` or `m`.
