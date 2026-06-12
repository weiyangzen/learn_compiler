# Research: sources/linux/drivers/net/phy/marvell10g.c

## Purpose

This file implements the Marvell Alaska X/M multi-gigabit PHY driver for Clause 45 devices such as mv88x3310, mv88x3340, mv88e2110, and mv88e2111. It manages firmware boot checks, host-side MACTYPE/interface selection, multi-gig copper and fiber status reporting, EDPD and downshift tunables, optional hwmon temperature reporting, WOL for supported variants, and MII/MDI port integration for combo-port topologies.

## Important APIs and Data Structures

- `struct mv3310_mactype` maps a hardware MACTYPE register value to validity, whether the host interface is fixed, and the 10G-side interface mode.
- `struct mv3310_chip` is the per-family operations table. It supplies downshift detection, supported-interface initialization, MACTYPE get/set/select callbacks, MACTYPE tables, and optional hwmon temperature-register access.
- `struct mv3310_priv` stores supported host interfaces, the selected MACTYPE, firmware version, downshift capability, and hwmon state.
- Core callbacks include `mv3310_probe()`, `mv3310_config_init()`, `mv3310_get_features()`, `mv3310_config_aneg()`, `mv3310_aneg_done()`, `mv3310_read_status()`, `mv3310_suspend()`, `mv3310_resume()`, and `mv3310_remove()`.
- Tunable helpers `mv3310_get_downshift()`, `mv3310_set_downshift()`, `mv3310_get_edpd()`, and `mv3310_set_edpd()` bridge ethtool tunables to PCS/VEND2 registers.
- `mv3310_drivers[]` registers four phylib entries, using custom `.match_phy_device` callbacks to distinguish single-port versus four-port 88x3310 and 5G-capable versus non-5G 88e211x variants.

## Control Flow

`mv3310_probe()` first requires a Clause 45 PHY with PMA/PMD and AN MMDs. It reads `MV_PMA_BOOT` and rejects devices whose firmware reported a fatal boot status. It then allocates `struct mv3310_priv`, reads two firmware-version registers, determines downshift support through the chip table, powers down the port to save power while idle, registers hwmon if enabled, initializes supported interface bits, and advertises up to two PHY ports.

`mv3310_config_init()` validates the configured host interface against the chip-supported bitmap, powers the PHY up, optionally selects a better MACTYPE from `phydev->host_interfaces`, reads the active MACTYPE, validates it against the family table, fills `phydev->possible_interfaces`, enables EDPD, and enables downshift if supported. MACTYPE writes differ by family: 21x0 devices use PMA registers plus a SerDes reinitialization sequence; 33x0 devices use VEND2 port-control registers and soft reset.

Autonegotiation starts in `mv3310_config_aneg()`. It configures MDIX, either forces PMA settings when autonegotiation is disabled or configures Clause 45 AN, then programs vendor 1000BASE-T advertisement because standard Clause 45 handling does not cover that mode for this hardware. `mv3310_aneg_done()` treats BASE-R PCS link as complete before falling back to generic Clause 45 AN completion.

Status reporting resets visible link state, checks BASE-R PCS first, and if fiber/BASE-R is not linked reads copper status via `MV_PCS_CSSR1`. Copper status resolves link, speed, duplex, MDIX, partner advertisement, and pause. When link is up, `mv3310_update_interface()` reports a fixed interface for rate-matching/USXGMII modes or derives SGMII/2500BASE-X/5GBASE-R/10G interface mode from wire speed.

## Dependencies

This file depends on Clause 45 phylib helpers, Marvell PHY IDs, ethtool tunables, hwmon when enabled, `phy_port` integration, and netdevice access for WOL MAC address programming. It uses PMA/PMD, PCS, AN, and VEND2 MMD registers and relies on generic helpers such as `genphy_c45_pma_read_abilities()`, `genphy_c45_an_config_aneg()`, `genphy_c45_check_and_restart_aneg()`, and `genphy_c45_loopback()`.

## Integration Points

- phylib binds the driver table through `module_phy_driver(mv3310_drivers)`.
- `mv3310_tbl[]` exposes MDIO module aliases for 88x3310 and 88e2110 ID families.
- hwmon integration registers a sanitized device name and exposes update interval plus temperature input.
- ethtool integrates through downshift/EDPD tunables and WOL callbacks for supported devices.
- `attach_mii_port` exposes 10GBASE-R host-side MII capabilities, and `attach_mdi_port` restricts undescribed non-SFP ports to Base-T medium reporting.

## Risks

- Firmware version and fatal-boot handling are early probe gates; failures here prevent the PHY from binding even if MDIO ID matching succeeds.
- MACTYPE selection affects the electrical host interface and can require SerDes reinitialization. Incorrect host-interface bitmaps can cause a PHY/MAC mismatch.
- Copper status uses vendor speed-resolution fields; missing `MV_PCS_CSSR1_RESOLVED` is treated as link down even if lower-level link bits are set.
- Downshift is firmware-version gated for 88x3310 because older firmware is documented in the driver as unreliable.
- WOL setup assumes `attached_dev` is present when programming the magic-packet MAC address.

## Test and Build Signals

Build signals include compiling with Clause 45 PHY support, optional `CONFIG_HWMON`, and no unresolved Marvell ID or phy_port symbols. Runtime signals include firmware version logging, successful power-up after probe power-down, valid MACTYPE logs when host interfaces request a change, correct `possible_interfaces`, link status across copper and BASE-R/fiber paths, ethtool EDPD/downshift get/set behavior, temperature reads when hwmon is enabled, WOL programming, and correct single-port/four-port or 5G/non-5G match selection.
