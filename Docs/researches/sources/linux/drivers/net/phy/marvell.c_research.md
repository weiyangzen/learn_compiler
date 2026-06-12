# Research: sources/linux/drivers/net/phy/marvell.c

## Purpose

This file implements the Linux phylib driver for a broad set of Clause 22 Marvell Ethernet PHYs, including 88E1101, 88E1111, 88E1121R, 88E1318S, 88E1510/1540/1545/1548, 88E3016, and several switch-family PHY IDs. It handles model-specific initialization, autonegotiation, copper/fiber status selection, interrupts, Wake-on-LAN, statistics, cable diagnostics, hwmon temperature sensors, LED control, loopback, and 88E1510 SerDes-side port attachment.

## Important APIs and Data Structures

- `struct marvell_priv` is the per-PHY private state. It stores accumulated ethtool stats, optional hwmon registration state, cable-test mode and TDR sweep parameters, and phase/pair state for older VCT diagnostics.
- `struct marvell_hw_stat` and `struct marvell_hw_stat_simple` describe ethtool statistic registers. The full variant includes a Marvell register page; the simple variant is used for PHYs without page switching.
- Page helpers `marvell_read_page()`, `marvell_write_page()`, and `marvell_set_page()` wrap `MII_MARVELL_PHY_PAGE` access and are installed in driver entries that need paged register operations.
- Core callbacks include `marvell_probe()`, `marvell_config_init()`, `marvell_config_aneg()`, `marvell_read_status()`, `marvell_config_intr()`, `marvell_handle_interrupt()`, `marvell_suspend()`, and `marvell_resume()`.
- Model-specific callbacks include `m88e1111_config_init()`, `m88e1510_config_init()`, `m88e1318_set_wol()`, `m88e1510_loopback()`, `marvell_vct7_cable_test_start()`, `marvell_vct5_cable_test_tdr_start()`, and LED callbacks such as `m88e1318_led_hw_control_set()`.
- `marvell_drivers[]` is the exported phylib driver table. `marvell_tbl[]` is the MDIO device ID table, and `module_phy_driver(marvell_drivers)` binds the callbacks into the module.

## Control Flow

At probe time, `marvell_probe()` allocates `struct marvell_priv`, assigns it to `phydev->priv`, and attempts hwmon registration when the selected driver entry supplies hwmon operations through `driver_data`.

Initialization flows through the driver-table `.config_init` callback selected by PHY ID. Generic setup calls `marvell_config_init()` and optional `marvell_of_reg_init()`, while many models add register-page programming for RGMII delays, SGMII/1000BASE-X/100BASE-FX mode selection, LEDs, errata, or downshift defaults. Autonegotiation typically starts with `marvell_config_aneg()` or a model-specific wrapper that programs Marvell advertisement/polarity registers before falling back to generic phylib restart logic.

Link reporting is centralized in `marvell_read_status()`. For PHYs advertising fiber support and not operating as SGMII, it first switches to the fiber page and reads fiber status. If fiber link is up, it deliberately leaves the PHY on the fiber page. If fiber is down, it switches back to the copper page and reads copper status. This means page state is part of link-mode semantics for combo PHYs.

Cable diagnostics have several paths. Newer VCT7 tests run by programming VCT7 control registers, polling `MII_VCT7_CTRL_IN_PROGRESS`, and translating per-pair results to ethtool cable-test events. TDR amplitude sweeps use VCT5 registers and keep the MDIO bus/page locked while iterating distances. Older 88E3082 and 88E1111 paths apply documented "magic" register sequences, then report results and fault lengths through ethtool netlink helpers.

Suspend/resume must account for copper and fiber pages. `marvell_suspend()` and `marvell_resume()` apply generic suspend/resume on both pages for fiber-capable PHYs. `m88e1510_resume()` adds a downshift-counter workaround by temporarily disabling and restoring downshift after resume.

## Dependencies

The file depends on phylib and ethtool PHY APIs through `struct phy_device`, `struct phy_driver`, generic PHY helpers, linkmode helpers, cable-test reporting helpers, and MDIO read/write helpers. It also depends on Marvell register definitions from the included Marvell PHY headers and on optional hwmon support guarded by `CONFIG_HWMON`.

Hardware access is primarily Clause 22 register access with Marvell page switching. Some features use standard MII registers such as `MII_BMCR`, `MII_BMSR`, `MII_CTRL1000`, and Marvell vendor pages for WOL, LEDs, VCT, and mode control.

## Integration Points

- phylib discovers matching PHY IDs through `marvell_tbl[]` and binds entries from `marvell_drivers[]`.
- ethtool integrates through statistics callbacks, PHY tunables, cable-test callbacks, LED hardware-control callbacks, WOL callbacks, and loopback support.
- hwmon integrates through driver-entry `driver_data` pointing at per-family temperature operations.
- `m88e1510_attach_mii_port()` exposes SGMII, 1000BASE-X, and 100BASE-FX SerDes-side port capabilities through `struct phy_port_ops`.
- Device-tree register initialization is accepted by `marvell_of_reg_init()` where available and lets firmware-specified register writes feed the initialization path.

## Risks

- Page state is fragile. Some paths intentionally leave the PHY on the fiber page when fiber link is active, while error paths try to restore copper. Any new access path must use save/restore helpers or understand the active medium.
- Cable tests disable autonegotiation and can leave link state disturbed if an error path skips reset or page restoration.
- Many initialization sequences use undocumented or hardware-specific registers. Small changes can regress only one PHY revision or board mode.
- WOL setup writes MAC address words from `attached_dev`; callers need an attached netdev before enabling magic-packet matching.
- TDR sweeps are MDIO-heavy and intentionally optimize page switching. Adding reads inside that loop can significantly lengthen diagnostic runtime.

## Test and Build Signals

Build coverage comes from compiling the Marvell PHY driver module with phylib, ethtool cable-test support, and optionally `CONFIG_HWMON`. Useful runtime signals include successful MDIO ID matching, clean probe logs, working link negotiation across copper and fiber, interrupt acknowledgement without storms, ethtool stats increments, WOL enable/disable behavior, LED trigger programming, and cable-test completion with per-pair results. For combo PHYs, regression testing should explicitly cover fiber-up, copper-up, both-down, suspend/resume, and page restoration after failed register operations.
