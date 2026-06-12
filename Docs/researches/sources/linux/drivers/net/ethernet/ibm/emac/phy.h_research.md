# Research: sources/linux/drivers/net/ethernet/ibm/emac/phy.h

## Purpose

`phy.h` declares the legacy MII PHY abstraction used by IBM EMAC before or alongside PHYLIB integration.

## Important APIs/Data Structures

- `struct mii_phy_ops` defines optional `init` and `suspend` hooks plus required-style link setup, poll, and read operations.
- `struct mii_phy_def` describes a PHY model by ID/mask, supported features, name, and operation table.
- `struct mii_phy` stores a live PHY instance: definition, advertising/features, address, interface mode, GPCS address, autoneg/speed/duplex/pause state, owning netdev, and MDIO callbacks.
- Exported helpers are `emac_mii_phy_probe()`, `emac_mii_reset_phy()`, and `emac_mii_reset_gpcs()`.

## Control Flow

The header supplies the data contract. `core.c` initializes MDIO callbacks and mode in `struct mii_phy`, calls `emac_mii_phy_probe()`, then drives link setup and polling through the selected `mii_phy_ops`.

## Dependencies

It references `struct net_device`, `u32`, and PHY mode constants through including C files. It assumes MDIO callbacks are supplied by the EMAC core and that feature bits use ethtool legacy constants.

## Integration Points

This abstraction bridges `core.c` and `phy.c`. The same `struct mii_phy` is also wrapped around PHYLIB devices in `core.c` by installing `emac_dt_mdio_phy_ops`, allowing older EMAC link-management code to call a uniform operation table.

## Risks

It is a legacy, driver-local PHY layer. Mixing it with PHYLIB requires careful field synchronization for advertising, pause, speed, duplex, and address. `gpcs_address` has special behavior for SGMII/TBI/RTBI and can be confused with the external PHY address.

## Test/Build Signals

Compilation validates that all operation users agree on prototypes. Runtime validation is indirect: PHY probe succeeds, ethtool reports expected link settings, autonegotiation and forced mode work, and GPCS reset does not disrupt external PHY access.
