# Research: sources/linux/include/linux/of_mdio.h

## Purpose
Declares OF helpers for MDIO bus registration, PHY discovery, fixed-link handling, and PHY connection from Device Tree.

## Important APIs/data structures
APIs include `of_mdiobus_register`, `devm_of_mdiobus_register`, `of_mdio_find_device`, `of_phy_find_device`, `of_phy_connect`, `of_phy_connect_with_fixed_link`, `of_phy_get_and_connect`, `of_phy_is_fixed_link`, fixed-link register/deregister helpers, and PHY mode helpers.

## Control flow
An MDIO controller registers a bus against its DT node; PHY consumers find child PHY nodes or fixed-link descriptions, connect a net_device to a PHY with a handler and interface mode, and deregister fixed links on teardown.

## Dependencies
Depends on OF, MDIO/PHY networking types, fixed PHY support, device-managed cleanup, and `phy_interface_t`.

## Integration points
Integrates DT Ethernet descriptions with MDIO bus enumeration, PHYLIB, fixed-link emulation, and netdev link management.

## Risks
PHY node references and fixed-link lifecycle must be balanced. Wrong PHY mode or address parsing can leave a netdev connected to the wrong transceiver or with broken link negotiation.

## Test/build signals
Build signals are networking drivers compiling under `CONFIG_OF_MDIO` and stubs. Runtime signals include registered PHY devices, successful `of_phy_connect`, and link state updates matching DT wiring.
