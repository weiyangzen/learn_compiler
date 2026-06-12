# Research: sources/linux/drivers/net/ethernet/allwinner/Kconfig

## Purpose
This Kconfig file declares the Allwinner Ethernet vendor menu and the `SUN4I_EMAC` option for the Allwinner A10 EMAC Fast Ethernet driver.

## Important APIs and Data Structures
`NET_VENDOR_ALLWINNER` is a boolean menu guard defaulting to enabled and depending on `ARCH_SUNXI`. `SUN4I_EMAC` is a tristate option depending on `ARCH_SUNXI` and `OF`; it selects `CRC32`, `MII`, `PHYLIB`, and `MDIO_SUN4I`.

## Control Flow
The Allwinner submenu is visible only for Sunxi architecture builds. When selected, the user can build the A10 EMAC driver built-in, as a module named `sun4i-emac`, or disabled.

## Dependencies
The driver requires Sunxi architecture, device tree support, phylib, MII helpers, CRC32 helpers, and the Sun4i MDIO controller support.

## Integration Points
`SUN4I_EMAC` controls the sibling Makefile rule that builds `sun4i-emac.o`. The selected PHY/MDIO options correspond to `of_phy_connect()` and PHY ethtool operations used in `sun4i-emac.c`.

## Risks
The architecture dependency prevents compile coverage on non-Sunxi builds unless dependency overrides are used. DMA engine use in the driver is optional at runtime and not selected here, so missing DMA support only disables the accelerated RX path.

## Test and Build Signals
Expected signals include the config prompt appearing on `ARCH_SUNXI`, `sun4i-emac.ko` being produced for module builds, and selected `PHYLIB`, `MII`, and `MDIO_SUN4I` symbols being enabled.
