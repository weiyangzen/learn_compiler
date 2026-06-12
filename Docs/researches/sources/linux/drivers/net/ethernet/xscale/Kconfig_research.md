# Research: sources/linux/drivers/net/ethernet/xscale/Kconfig

## Purpose
This Kconfig fragment defines the Intel XScale IXP Ethernet vendor menu, the IXP4xx Ethernet driver option, and the optional IXP46x PTP hardware clock support that is tied to that Ethernet driver.

## Important APIs and Data Structures
- `config NET_VENDOR_XSCALE` gates the XScale IXP device menu and depends on Intel vendor support plus ARM IXP4xx platform, NPE, and queue-manager support.
- `config IXP4XX_ETH` is the tristate Ethernet driver option. It depends on `ARM`, `ARCH_IXP4XX`, `IXP4XX_NPE`, `IXP4XX_QMGR`, and `OF`, and selects `PHYLIB`, `OF_MDIO`, and `NET_PTP_CLASSIFY`.
- `config PTP_1588_CLOCK_IXP46X` is a bool enabled only with `IXP4XX_ETH` and compatible PTP clock configuration.

## Control Flow
If `NET_VENDOR_XSCALE` is enabled, Kconfig exposes the IXP4xx Ethernet option. Enabling `IXP4XX_ETH` can also enable the IXP46x PTP clock by default when the global PTP clock class is built in or co-built with the Ethernet module. The dependency expression prevents this driver from appearing outside the narrow IXP4xx ARM platform.

## Dependencies
The fragment binds the Ethernet driver to platform support for NPE firmware engines and hardware queues. PHY and OF MDIO are selected because `ixp4xx_eth.c` registers/uses an MDIO bus and connects PHYs from device tree. `NET_PTP_CLASSIFY` is selected for PTP packet classification in hardware timestamp support.

## Integration Points
`CONFIG_IXP4XX_ETH` controls both `ixp4xx_eth.o` and, when `CONFIG_PTP_1588_CLOCK_IXP46X` is set, `ptp_ixp46x.o` in the sibling Makefile. The PTP option's help text describes SO_TIMESTAMPING use, matching the netdev timestamping hooks in `ixp4xx_eth.c`.

## Risks
The PTP option is bool but its help text mentions module naming; actual linkage is constrained through the Ethernet object rule. Dependency mismatches between `PTP_1588_CLOCK` and `IXP4XX_ETH` can affect whether `ixp46x_ptp_find()` is a real exported symbol or the inline stub from the header. The vendor menu's platform dependencies are strict and may hide options during randconfig testing.

## Test and Build Signals
Configuration tests should cover `IXP4XX_ETH=y/m`, PTP enabled and disabled, and absence of IXP4xx platform prerequisites. Build signals are selected PHY/OF_MDIO/PTP classifier symbols and the object set emitted by the Makefile. Runtime behavior belongs to the two C files.
