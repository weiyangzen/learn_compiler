# Research: sources/linux/drivers/net/ethernet/samsung/Kconfig

## Purpose
This Kconfig file declares the Samsung Ethernet vendor menu and the SXGBE Ethernet driver option.

## Important APIs/Data Structures
- `config NET_VENDOR_SAMSUNG` is a boolean vendor gate defaulting to `y`.
- `config SXGBE_ETH` is a tristate option for the Samsung 10G/2.5G/1G SXGBE Ethernet driver.
- `SXGBE_ETH` depends on `HAS_IOMEM`, `HAS_DMA`, and `PTP_1588_CLOCK_OPTIONAL`, and selects `PHYLIB` and `CRC32`.

## Control Flow
When `NET_VENDOR_SAMSUNG` is enabled, the configurator exposes `SXGBE_ETH`. Choosing `SXGBE_ETH=y` builds the driver into the kernel; choosing `m` builds the `samsung-sxgbe` module.

## Dependencies
The driver is only selectable on platforms with MMIO and DMA support and optional PTP 1588 clock infrastructure. It pulls in PHY library and CRC32 support for PHY management and checksum/hash operations.

## Integration Points
The symbol `CONFIG_SXGBE_ETH` controls `sources/linux/drivers/net/ethernet/samsung/Makefile` and the nested `sxgbe/Makefile`, which build the SXGBE object list.

## Risks
The vendor gate defaulting to `y` means the submenu is broadly visible, but actual driver build still requires `SXGBE_ETH`. Missing platform-specific dependencies outside this file could allow selection on systems that compile but cannot probe useful hardware.

## Test/Build Signals
Kconfig validation should confirm `SXGBE_ETH` appears only under the Samsung vendor menu and that module builds produce `samsung-sxgbe`. Build failures may indicate missing selected dependencies, stale PTP/PHY API usage, or missing objects in the SXGBE Makefile.
