# Research: sources/linux/drivers/net/ethernet/wangxun/ngbe/ngbe_mdio.c

## Purpose
`ngbe_mdio.c` implements ngbe MDIO bus access and phylink MAC callbacks. It bridges internal or external PHY access to the Linux PHY/phylink subsystem and updates MAC/link hardware when link state changes.

## important APIs/data structures
The public API is `ngbe_mdio_init()`. Local callbacks include Clause 22 read/write functions, phylink `mac_config`, `mac_link_down`, and `mac_link_up`, and `ngbe_phylink_init()`. It uses `struct wx`, `struct mii_bus`, `struct phy_device`, `struct phylink_config`, and `struct phylink_mac_ops`.

## control flow
MDIO initialization allocates a managed MII bus, assigns read/write callbacks based on `wx->mac_type`, registers the bus, finds the first PHY, initializes link state, and creates a phylink instance. Link-up configures flow control, records LAN speed, enables MAC Tx/Rx behavior, updates `wx->speed`, refreshes PTP cyclecounter if needed, and notifies VFs. Link-down clears speed, refreshes PTP if needed, and notifies VFs of link loss.

## Dependencies
This file depends on Linux ethtool, iopoll, PCI, and PHY/phylink APIs, shared `wx_type.h`, `wx_ptp.h`, `wx_hw.h`, `wx_sriov.h`, and local `ngbe_type.h`/`ngbe_mdio.h`.

## integration points
`ngbe_main.c` calls `ngbe_mdio_init()` during probe and later connects/disconnects the PHY in open/close. SR-IOV link notification is integrated through `wx_ping_all_vfs_with_link_status()`.

## Risks
The internal PHY path returns `0xffff` for nonzero PHY addresses, so PHY discovery depends on address zero. Link-up programs a fixed 1G MAC speed field even for 10/100 cases while separate LAN speed is updated, so hardware interpretation must match this design. VF notification depends on phylink callbacks firing.

## test/build signals
Runtime signals include successful `devm_mdiobus_register()`, `phy_find_first()`, `phy_attached_info()`, carrier changes through phylink, and VF link notification. Build signal is inclusion in `ngbe-objs`.
