# Research: sources/linux/drivers/net/ethernet/hisilicon/hibmcge/hbg_mdio.c

## Purpose
Implements HIBMCGE MDIO bus operations, PHY/fixed-PHY setup, link adjustment, flow-control negotiation, and recovery for MAC-to-PHY NP link failures.

## Important APIs/Data Structures
Exports `hbg_mdio_init`, `hbg_phy_start`, `hbg_phy_stop`, and `hbg_fix_np_link_fail`. Internal APIs include C22 MDIO read/write, command send/wait helpers, `hbg_phy_adjust_link`, fixed PHY init/uninit, and direct PHY connect/disconnect.

## Control Flow
Initialization uses device specs to decide fixed PHY versus MDIO bus. For a real PHY it allocates/registers an MII bus, installs clause 22 read/write callbacks, finds the configured PHY address, initializes MDIO command timing, then connects the PHY in SGMII mode. Link adjustment maps PHY speed to HIBMCGE SGMII port mode, updates cached MAC state, calls hardware link adjustment, configures pause if autoneg is enabled, and prints PHY status. NP link repair retries PHY stop/start under RTNL up to a fixed count.

## Dependencies
Depends on PHYLIB, fixed PHY helpers, rtnetlink, `hbg_hw` register/link/pause helpers, and MDIO register masks from `hbg_reg.h`.

## Integration Points
Called during probe init; open/stop call `hbg_phy_start/stop`; service work calls NP link repair; ethtool link and pause settings operate on the connected PHY.

## Risks
Only clause 22 operations are implemented. MDIO timeout returns can block probe or PHY access. Fixed PHY mode assumes 1G full duplex with pause. NP link repair relies on repeated PHY restart and can mask deeper hardware issues.

## Test/Build Signals
Signals include MDIO bus registration, PHY attachment logs, link status changes updating MAC registers, ethtool link settings working, and no repeated MDIO timeout or NP link failure logs.
