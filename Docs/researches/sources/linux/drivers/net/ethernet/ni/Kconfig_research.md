# Research: sources/linux/drivers/net/ethernet/ni/Kconfig

## Purpose
This Kconfig fragment defines the National Instruments Ethernet vendor menu and the NI XGE management Ethernet driver option.

## Important APIs/Data Structures
It defines `config NET_VENDOR_NI` as a vendor gate and `config NI_XGE_MANAGEMENT_ENET` as a tristate driver option. The driver depends on `HAS_IOMEM` and `HAS_DMA`, selects `PHYLIB`, and selects `OF_MDIO` when Open Firmware support is enabled.

## Control Flow
Kconfig evaluation first exposes the vendor gate. If `NET_VENDOR_NI` is enabled, the XGE management Ethernet option becomes available. Selecting it controls whether `nixge.o` is built through the Makefile.

## Dependencies
The fragment depends on the Linux Kconfig system and related symbols for IO memory, DMA, PHY library, and optional OF MDIO support.

## Integration Points
It integrates the NI Ethernet driver into the broader `drivers/net/ethernet` configuration hierarchy. The associated Makefile consumes `CONFIG_NI_XGE_MANAGEMENT_ENET`.

## Risks
Dependency or select mistakes can expose a driver on platforms lacking required IO/DMA support or omit required PHY/MDIO support. The vendor gate defaults to `y`, so downstream options are visible by default.

## Test/Build Signals
Configuration signals include `NET_VENDOR_NI` visibility and `NI_XGE_MANAGEMENT_ENET` tristate availability. Build signal is whether `nixge.o` is included when the tristate is `y` or `m`.
