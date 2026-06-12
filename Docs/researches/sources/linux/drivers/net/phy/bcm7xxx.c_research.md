# Research: sources/linux/drivers/net/phy/bcm7xxx.c

## Purpose

This file supports Broadcom BCM7xxx internal Ethernet PHYs across 40nm, 28nm, and 16nm families. It applies analog front-end workarounds, EEE/APD setup, shadow-register access for EPHY MMD emulation, suspend/resume handling, statistics preservation, and downshift tunables.

## Important APIs/Data Structures

- `struct bcm7xxx_phy_priv` stores a per-PHY statistics shadow buffer.
- AFE configuration helpers include `bcm7xxx_28nm_*_afe_config_init()` and `bcm7xxx_16nm_ephy_afe_config()`.
- `bcm7xxx_28nm_ephy_read_mmd()` and `bcm7xxx_28nm_ephy_write_mmd()` emulate selected AN/PCS MMD accesses through shadow mode 2.
- Driver macros `BCM7XXX_28NM_GPHY`, `BCM7XXX_28NM_EPHY`, `BCM7XXX_40NM_EPHY`, and `BCM7XXX_16NM_EPHY` build the `phy_driver` table for many SoC PHY IDs.

## Control Flow

- Probe for 28nm/16nm variants allocates private stats storage, optionally enables the MDIO clock, and performs a dummy BMSR read to work around first-MDIO-transaction failures after reset.
- 28nm GPHY init determines revision and patch data, applies the matching AFE workaround, enables jumbo frames, reads downshift state, enables EEE only when downshift is disabled, and enables auto power-down.
- 28nm EPHY init uses shadow mode 2 to program EEE registers and APD, with an extra AFE workaround for revision `0x01`.
- 16nm EPHY init performs a soft reset, long PLL/AFE calibration sequence, EEE enablement, DLL auto-power-down setup, and APD enablement.
- Suspend for 28nm/16nm variants snapshots Broadcom stats under `phydev->lock` before `genphy_suspend()`. Resume reapplies the same workaround sequence and restarts generic autonegotiation.

## Dependencies

- Linux phylib, MDIO, delay, bitops, and optional clock APIs.
- Broadcom IDs and flags from `<linux/brcmphy.h>`.
- Shared helpers from `bcm-phy-lib.h` for AFE, misc, shadow, EEE, APD, jumbo, downshift, and stats operations.

## Integration Points

- phylib binds many internal SoC PHY IDs through the `bcm7xxx_driver[]` table and `bcm7xxx_tbl`.
- ethtool statistics are exported through shared Broadcom stats helpers and the per-PHY stats buffer.
- ethtool downshift tunables are provided for 28nm GPHY variants.
- The custom EPHY MMD read/write callbacks allow generic EEE code to access a limited set of AN/PCS registers on hardware that lacks Clause 45.

## Risks

- The AFE sequences are revision-specific register programming recipes; moving, skipping, or generalizing writes can break analog link margins.
- Shadow mode access must always restore the mode bit; failures in the middle of read/write sequences can leave later MDIO accesses targeting the wrong bank.
- EEE is intentionally disabled when downshift is enabled because it can prevent successful link-up; tunable changes must preserve that coupling.
- The 16nm configuration includes delays and calibration-derived RCAL values; shortening delays or changing arithmetic can destabilize startup.

## Test/Build Signals

- Build signal: all generated `phy_driver` entries should compile against current Broadcom PHY IDs and helper APIs.
- Runtime signal: probe should log PHY revision once and recover from the first dummy MDIO read quirk.
- Resume signal: links should recover after suspend/resume with AFE workarounds reapplied.
- EEE/downshift signal: changing the downshift tunable should update EEE advertisement and restart autonegotiation.
