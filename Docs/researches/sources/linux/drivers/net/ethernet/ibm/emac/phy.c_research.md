# Research: sources/linux/drivers/net/ethernet/ibm/emac/phy.c

## Purpose

`phy.c` implements the legacy MII PHY support used by the IBM EMAC driver when a PHYLIB `phy-handle` path is not used. It resets PHYs, discovers known PHY models, configures autonegotiation or forced links, and reads link status.

## Important APIs/Data Structures

- `emac_mii_reset_phy()` resets a normal PHY through BMCR.
- `emac_mii_reset_gpcs()` resets an internal GPCS PHY and applies SGMII recommended register settings.
- Generic operations `genmii_setup_aneg()`, `genmii_setup_forced()`, `genmii_poll_link()`, and `genmii_read_link()` implement standard MII behavior.
- PHY-specific init routines cover CIS8201, BCM5248, Marvell 88E1111/88E1112, ET1011C, and Atheros AR8035.
- `mii_phy_table` is the ordered match table, ending in a generic catch-all.
- `emac_mii_phy_probe()` fills a `struct mii_phy` with address, matched definition, features, and default advertising.

## Control Flow

The EMAC core provides MDIO callbacks in `struct mii_phy`, then calls `emac_mii_phy_probe()` for candidate addresses. Probe resets the PHY, reads ID registers, finds a matching definition, derives feature bits from BMSR/ESTATUS when the definition does not hard-code them, and initializes advertising. The core then optionally calls the definition's `init()` and starts autonegotiation or forced highest-speed mode.

## Dependencies

The file depends on Linux MII and ethtool legacy `SUPPORTED_*`/`ADVERTISED_*` bit definitions, delay helpers, netdev types, and the EMAC-provided MDIO read/write callbacks. It includes `emac.h` for PHY interface modes and `phy.h` for structures.

## Integration Points

`core.c` uses this file for non-DT PHY probing and GPCS reset. EtHTool link-setting operations eventually call the `mii_phy_ops` selected here. PHY-specific init is needed for board-level quirks such as RGMII trace delay, SGMII page programming, and clock/bypass settings.

## Risks

Legacy feature bits can diverge from modern PHYLIB expectations. PHY-specific magic register writes are model-sensitive and can break boards with similar IDs but different strapping. Reset timeouts and MDIO read errors map to probe failure, so clock workarounds in `core.c` are tightly coupled. The generic catch-all prevents NULL matches but may configure unknown PHYs too optimistically.

## Test/Build Signals

Build requires legacy MII definitions still available. Runtime signals include successful PHY detection log, correct advertised modes, link-up/down polling, ethtool link setting changes, SGMII/GPCS operation, and traffic at 10/100/1000 with expected duplex and pause behavior.
