# Research: sources/linux/drivers/net/ethernet/tehuti/tn40_phy.c

## Purpose

This file connects the TN40xx MAC to the kernel phylink framework. It finds the PHY on the MDIO bus, creates a phylink instance for XAUI 10G operation, and implements MAC link callbacks that start and stop the network queue while programming TN40 link speed.

## Important APIs/Data Structures

- `tn40_config_to_priv()` converts a `struct phylink_config` back to the containing `struct tn40_priv`.
- `tn40_mac_ops` provides `.mac_config`, `.mac_link_up`, and `.mac_link_down` callbacks to phylink.
- `tn40_phy_register()` finds the PHY, initializes `priv->phylink_config`, creates the phylink object, and stores `priv->phydev` and `priv->phylink`.
- `tn40_phy_unregister()` destroys the phylink instance.
- `tn40_link_up()` calls `tn40_set_link_speed(priv, speed)` and wakes the netdev queue.
- `tn40_link_down()` stops the netdev queue and calls `tn40_set_link_speed(priv, 0)`.

## Control Flow

- `tn40_probe()` initializes the MDIO bus first, then calls `tn40_phy_register()`.
- `tn40_phy_register()` uses `phy_find_first(priv->mdio)`; failure returns `-ENODEV` and aborts probe.
- The phylink config is set for `PHYLINK_NETDEV`, uses the netdev device, advertises `MAC_10000FD`, and marks `PHY_INTERFACE_MODE_XAUI` as supported.
- `phylink_create()` is called with no firmware node and a fixed XAUI interface, using `tn40_mac_ops`.
- During runtime, `tn40_open()` and `tn40_close()` in `tn40.c` manage phylink start/stop, causing link callbacks here to program MAC speed and queue state.

## Dependencies

- `tn40.h` for `struct tn40_priv` and `tn40_set_link_speed()`.
- Kernel netdevice, PCI, PHY, MDIO, and phylink APIs.
- A working MDIO bus from `tn40_mdiobus_init()` and at least one discoverable PHY.

## Integration Points

- Integrates TN40xx with standard ethtool link settings because `tn40.c` forwards link-ksettings queries to phylink.
- Integrates link state with netdev queue control through `netif_wake_queue()` and `netif_stop_queue()`.
- Integrates phylink MAC-side speed changes with hardware programming through `tn40_set_link_speed()`.

## Risks

- Only `MAC_10000FD` and XAUI are advertised. Boards requiring other modes or speeds would not be represented by this phylink configuration.
- `tn40_mac_config()` is empty, so all relevant MAC programming must happen in link-up/link-down paths or elsewhere.
- `phy_find_first()` assumes the first PHY on the MDIO bus is the intended one. Multi-PHY or unexpected bus layouts could bind incorrectly.
- `tn40_phy_unregister()` assumes `priv->phylink` was created successfully before it is called.

## Test/Build Signals

- Build signal: this file must link with `tn40_set_link_speed()` from `tn40.c`.
- Probe signal: failure log `PHY isn't found` means MDIO registration or PHY discovery did not produce a usable PHY.
- Runtime signal: link-up should call into `tn40_set_link_speed()` with the negotiated speed and wake the queue; link-down should stop the queue and program speed zero.
- Ethtool signal: link settings reported through `tn40_ethtool_get_link_ksettings()` should reflect phylink state.
