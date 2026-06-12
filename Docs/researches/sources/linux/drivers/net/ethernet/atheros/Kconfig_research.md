# Research: sources/linux/drivers/net/ethernet/atheros/Kconfig

## Purpose
This Kconfig file exposes Atheros/Qualcomm Ethernet driver choices, including platform AR7xxx/AR9xxx `ag71xx`, legacy ATL drivers, and PCIe `alx`.

## Important APIs/Data Structures
- `NET_VENDOR_ATHEROS` gates all Atheros Ethernet options and depends on PCI, ATH79, or COMPILE_TEST.
- `AG71XX` enables the AR7xxx/AR9xxx built-in MAC driver and selects PHYLINK.
- `ALX` enables Qualcomm Atheros AR816x/AR817x PCIe Ethernet support and selects CRC32 and MDIO.
- ATL entries select CRC32 and MII for older PCI drivers.

## Control Flow
When the vendor option is enabled, individual driver symbols become visible based on platform dependencies. The symbols then control parent/subdirectory Makefiles.

## Dependencies
`AG71XX` depends on `ATH79` or `COMPILE_TEST`; `ALX` and ATL drivers depend on `PCI`. `AG71XX` selects `PHYLINK` and implies `NET_SELFTESTS`; `ALX` selects `MDIO`.

## Integration Points
The symbols feed `sources/linux/drivers/net/ethernet/atheros/Makefile` and the `alx/Makefile`. Runtime integration differs by driver: `ag71xx` is OF/platform/phylink-based, while `alx` is PCI/MDIO/netdev based.

## Risks
Vendor gating can hide driver options if neither PCI nor ATH79 nor COMPILE_TEST is enabled. `AG71XX`'s implied selftests affect ethtool self-test availability when the support is configured.

## Test/Build Signals
Configuration tests should confirm option visibility under PCI, ATH79, and COMPILE_TEST configurations. Build signals are successful compilation for `CONFIG_AG71XX` and `CONFIG_ALX` in relevant configs.
