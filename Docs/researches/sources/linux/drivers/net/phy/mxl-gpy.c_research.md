# Research: sources/linux/drivers/net/phy/mxl-gpy.c

## Purpose
`mxl-gpy.c` is the phylib driver for MaxLinear GPY and MxL862xx Ethernet PHYs. It supports Clause 45 capability discovery, copper link setup up to 2.5G, SGMII/2500BASE-X in-band behavior, Wake-on-LAN, loopback handling, LED control, hardware monitoring, interrupts, and PHY error statistics.

## Important APIs/data structures
The central private state is `struct gpy_priv`, which stores a mailbox mutex, firmware version, WoL flags, accumulated RX error count, and loopback re-entry timing. The driver table `gpy_drivers[]` binds many PHY IDs to callbacks such as `gpy_probe()`, `gpy_config_aneg()`, `gpy_read_status()`, `gpy_config_intr()`, `gpy_handle_interrupt()`, `gpy_set_wol()`, LED callbacks, and statistics callbacks. Important registers include `PHY_CTL1` for MDIX, `PHY_MIISTAT` for link speed/duplex/link, `PHY_IMASK`/`PHY_ISTAT` for interrupts, `PHY_FWV` for firmware version, vendor MMD `VSPEC1_SGMII_CTRL` for SGMII autonegotiation, and vendor MMD WoL registers. Optional hwmon support uses `gpy_hwmon_read()` or `mxl862x2_hwmon_read()` depending on the device.

## Control flow
Probe first ensures Clause 45 IDs are available, allocates `gpy_priv`, initializes the mailbox lock, disables IRQ use unless `maxlinear,use-broken-interrupts` is present, reads firmware version, registers hwmon, and logs firmware details. Configuration initialization selects the RX error counter and, for GPY21x, advertises SGMII and 2500BASE-X as possible interfaces. Autonegotiation either forces PMA settings when autoneg is disabled, or configures MDIX, generic C45 AN, 1000BASE-T advertisement, restart decisions, and a firmware-specific SGMII re-aneg workaround. Status reads update link, LPA, speed/duplex from `PHY_MIISTAT`, dynamically switch host interface between SGMII and 2500BASE-X, then update master/slave and MDIX state. Interrupt handling reads `PHY_ISTAT`, works around stuck interrupt lines by doing a mailbox read for link/speed changes, and triggers the phylib state machine.

## Dependencies
This file depends on Linux phylib, MII and MDIO helpers, Clause 45 generic helpers from `phy-c45.c`, bitfield helpers, netdevice state for WoL MAC address, hwmon when enabled, polynomial helpers for temperature conversion, and LED trigger definitions. It uses generic helpers such as `genphy_c45_pma_read_abilities()`, `genphy_c45_an_config_aneg()`, `genphy_c45_read_lpa()`, `genphy_c45_restart_aneg()`, `genphy_read_master_slave()`, `genphy_suspend()`, and `genphy_resume()`.

## Integration points
The phylib registration via `module_phy_driver(gpy_drivers)` exposes the device matches in `gpy_tbl`. MAC drivers consume link state and interface changes through `phydev->speed`, `phydev->duplex`, and `phydev->interface`. Ettool integrates through WoL, LED, loopback, and PHY statistics callbacks. Hwmon exposes temperature. Device properties affect IRQ behavior and firmware-specific behavior indirectly through runtime reads.

## Risks
Mailbox reads are serialized because interrupt-line behavior can stall internal access; missing that serialization would risk MDIO races. The SGMII re-aneg workaround is firmware-version-sensitive and includes polling delays, so regressions can affect boot or link recovery. Interface switching changes MAC-facing mode dynamically and depends on MAC support. WoL setup assumes an attached netdev and correct MAC address. Loopback includes firmware-specific reset fallback for old GPY115 firmware. The source currently contains a duplicated-looking `ret = phy_set_bits_mmd(...)` line in the visible WoL block, which is a build-risk area to verify in compilation.

## Test/build signals
Build signals are successful compilation of the PHY driver with optional `CONFIG_HWMON` and LED support paths, plus no warnings around the WoL block. Runtime signals include correct PHY ID binding, firmware log output, `ethtool` speed/duplex/interface reporting at 10/100/1000/2500, MDIX reporting, LED trigger configuration, WoL magic/link wake programming, hwmon temperature reads, link-change interrupt behavior with the broken-interrupt property, and `ethtool --phy-statistics` RX error accumulation.
