# Research: sources/linux/drivers/net/pcs/Kconfig

## Purpose
This Kconfig file defines selectable PCS-layer driver options for Synopsys XPCS, NXP Lynx, MediaTek LynxI, and Renesas MIIC drivers.

## Important APIs/Data Structures
- `PCS_XPCS` is a tristate option for Synopsys DesignWare Ethernet XPCS and selects `PHYLINK`.
- `PCS_LYNX` is a tristate helper option for NXP Layerscape/QorIQ Lynx PCS.
- `PCS_MTK_LYNXI` is a tristate helper option that selects `PHY_COMMON_PROPS` and `REGMAP`.
- `PCS_RZN1_MIIC` is a visible tristate option depending on OF and Renesas architecture or compile testing.

## Control Flow
Kconfig has no runtime flow. It controls which source files are compiled and which dependencies are selected.

## Dependencies
The options map to phylink, regmap, PHY common property parsing, OF, and Renesas platform support. `COMPILE_TEST` allows broader build coverage for MIIC.

## Integration Points
The Makefile in the same directory consumes these symbols to build the XPCS composite module and individual PCS helper drivers. MAC drivers select or depend on these symbols when they need PCS implementations.

## Risks
Missing dependency selections can cause compile failures in helper libraries that use phylink, regmap, or property APIs. Invisible helper options rely on other drivers selecting them correctly.

## Test/Build Signals
Build matrix signals should include `PCS_XPCS=m/y`, `PCS_LYNX=m/y`, `PCS_MTK_LYNXI=m/y`, and `PCS_RZN1_MIIC=m/y` under `COMPILE_TEST`, with OF-enabled and Renesas-target configurations.
