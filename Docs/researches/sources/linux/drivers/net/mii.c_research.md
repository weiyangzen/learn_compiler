# Research: sources/linux/drivers/net/mii.c

## Purpose
Legacy MII helper library for Ethernet drivers using Clause 22 PHY register access without full phylib management. It translates MII register state into ethtool settings, changes advertised/forced link modes, checks carrier/duplex, and implements generic MII ioctls.

## Important APIs/Data Structures
The central input is `struct mii_if_info`, which supplies `dev`, `phy_id`, masks, flags such as `supports_gmii`, cached duplex/advertising state, and `mdio_read`/`mdio_write` callbacks. Exported APIs include `mii_ethtool_gset()`, `mii_ethtool_get_link_ksettings()`, `mii_ethtool_sset()`, `mii_ethtool_set_link_ksettings()`, `mii_check_gmii_support()`, `mii_link_ok()`, `mii_nway_restart()`, `mii_check_link()`, `mii_check_media()`, and `generic_mii_ioctl()`.

## Control Flow
Getters read BMCR/BMSR and, when GMII is supported, CTRL1000/STAT1000, then fill legacy `ethtool_cmd` or modern `ethtool_link_ksettings` fields. Setters validate requested speed, duplex, port, PHY address, autoneg mode, and GMII support; autoneg mode rewrites advertisement registers and restarts negotiation, while forced mode rewrites BMCR and updates cached duplex/force state. Link helpers double-read BMSR to account for latched status and update carrier. Media checks compare old/new carrier, derive duplex from advertised and link partner ability, optionally log link state, and report duplex changes. The ioctl helper implements `SIOCGMIIPHY`, `SIOCGMIIREG`, and `SIOCSMIIREG` with cached state updates for BMCR and ADVERTISE writes.

## Dependencies
The file depends on netdevice carrier APIs, ethtool legacy and link-mode conversion helpers, MII register definitions from `<linux/mii.h>`, and driver-provided MDIO callbacks. It exports GPL symbols for older Ethernet drivers.

## Integration Points
Network drivers embed or allocate `struct mii_if_info`, wire callbacks to their MDIO access method, and delegate ethtool/ioctl/link polling work to these helpers. The helpers update `netif_carrier_on/off()` and cached state but do not create or register PHY devices.

## Risks
This is a compatibility library with limited capability modeling: it assumes twisted-pair MII, Clause 22 MDIO, internal transceiver, and only 10/100/1000 speeds. Drivers must serialize MDIO callbacks if their hardware requires it. Cached advertising/duplex state can diverge if other code writes registers directly. `generic_mii_ioctl()` allows raw register access and can change link behavior.

## Test/Build Signals
Build signals are exported symbols resolving for legacy drivers. Runtime signals include correct `ethtool` speed/duplex/autoneg reporting, successful forced/autoneg changes through driver ethtool hooks, carrier transitions from `mii_check_link()`, link-up/link-down logs from `mii_check_media()`, and functional `SIOCGMIIREG`/`SIOCSMIIREG` ioctl paths.
