# Research: sources/linux/drivers/net/phy/teranetics.c

## Purpose
This file implements support for the Teranetics TN2020 10G PHY. It provides custom autonegotiation completion and status handling for copper versus fiber mode.

## Important APIs and data structures
The driver registers one `struct phy_driver` entry with `PHY_10GBIT_FEATURES`, `gen10g_config_aneg`, `teranetics_aneg_done()`, `teranetics_read_status()`, and a custom `match_phy_device()`.

Important register logic uses VEND1 register 93 to distinguish copper/fiber behavior, PHYXS lane status bits, and AN `MDIO_STAT1` link status.

## Control flow
`teranetics_aneg_done()` checks VEND1 register 93. If it indicates copper mode, it delegates to `genphy_c45_aneg_done()`; otherwise it reports autonegotiation complete for fiber mode.

`teranetics_read_status()` defaults the PHY to link up at 10G full duplex. In copper mode, it checks PHYXS lane sync/alignment bits and AN link status; missing lane readiness or AN link status clears `phydev->link`.

Device matching checks `phydev->c45_ids.device_ids[3]` against the TN2020 ID.

## Dependencies
The file depends on phylib Clause 45 helpers, MDIO MMD constants, MII/ethtool definitions, and module registration macros.

## Integration points
It integrates with phylib as a Clause 45 10G PHY driver and with the MDIO device table for module autoloading. It relies on generic 10G autoneg configuration while overriding status interpretation.

## Risks
VEND1 register 93 is treated as the copper/fiber discriminator; if firmware or hardware revisions change that meaning, link reporting can be wrong. The status path defaults to 10G full duplex and link up before checks, so unhandled error paths or unexpected modes could be optimistic.

## Test and build signals
Build signals are successful compilation with Clause 45 phylib support. Runtime signals include matching TN2020 through C45 IDs, correct copper link down when lane sync/alignment is absent, correct AN link status handling, and fiber mode reporting without false autoneg wait.
