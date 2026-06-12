# Research: sources/linux/drivers/net/phy/nxp-tja11xx.c

## Purpose
`nxp-tja11xx.c` is the Clause 22 driver for NXP TJA1100, TJA1101, TJA1102, and TJA1102S 100BASE-T1 automotive PHYs. It handles fixed-speed configuration, master/slave selection, wake/power modes, interface mode programming, SQI, diagnostics statistics, hwmon alarms, interrupts, TJA1102 dual-port registration, and cable tests.

## Important APIs/data structures
`struct tja11xx_priv` stores the owning PHY, optional work item for TJA1102 port 1 registration, and DT-derived flags. `struct tja11xx_phy_stats` describes named ethtool counters and status bits. Important callbacks include `tja11xx_probe()`, `tja1102_p0_probe()`, `tja11xx_config_init()`, `tja11xx_config_aneg()`, `tja11xx_read_status()`, `tja11xx_config_intr()`, `tja11xx_handle_interrupt()`, `tja11xx_cable_test_start()`, and `tja11xx_cable_test_get_status()`. Registers are primarily Clause 22 vendor registers such as `MII_ECTRL`, `MII_CFG1`, `MII_CFG2`, `MII_INTSRC`, `MII_INTEN`, `MII_COMMSTAT`, `MII_EXTSTAT`, and `MII_COMMCFG`.

## Control flow
Probe allocates private state, parses `nxp,rmii-refclk-in`, and registers hwmon alarms. TJA1102 port 0 probe additionally schedules work that discovers/registers port 1 at the next MDIO address from child nodes. Config init enables protected register writes, forces 100 Mbps full duplex with autoneg disabled, programs MII/RMII/revMII interface mode by PHY type, enables auto operation where needed, clears sleep confirmation, sets sleep-request timeout, wakes the PHY, and acknowledges interrupts. Config-aneg programs master/slave force mode and opportunistically runs a cable test when link is down. Status uses generic link update, reads master/slave from `MII_CFG1`, and validates link with `MII_COMMSTAT_LINK_UP`. Cable tests disable auto operation, wake the PHY, disable link control, start test, then map short/open bits in `MII_EXTSTAT` to ethtool results.

## Dependencies
The driver depends on phylib, MII helpers, ethtool cable-test netlink APIs, hwmon, device-tree MDIO helpers for dual-port registration, delayed work infrastructure, and generic `genphy_*` helpers. It does not depend on the Clause 45 NXP files.

## Integration points
Phylib consumes the driver table `tja11xx_driver[]`, including custom match functions for TJA1102 port 0 and port 1. Device tree child nodes integrate with the port 1 registration path. Ettool integrates through SQI, stats, and cable-test callbacks. Hwmon exposes overtemperature and undervoltage alarm status. Interrupt handling reports temperature/undervoltage warnings and triggers phylib on link changes.

## Risks
The TJA1102 port 1 registration path assumes the second port is at `addr + 1` and uses a synthetic PHY ID because the real port 1 ID is zero. Workqueue registration must not race with bus/device lifetime. `tja11xx_config_aneg_cable_test()` runs diagnostics automatically when link is down, which can interact with normal link setup. The hwmon alarm read branches appear to map `hwmon_in` to temperature and `hwmon_temp` to undervoltage bits by code path, so alarm naming should be verified. Power-mode wake transitions depend on polling and protected register writes.

## Test/build signals
Build signals include successful compilation with OF MDIO and hwmon combinations. Runtime signals include probe for each TJA110x model, port 1 creation for TJA1102, correct MII/RMII/revMII programming, forced 100/full link status, master/slave reporting, SQI values, ethtool stats, cable-test results, temperature/undervoltage warnings on interrupts, and clean behavior when child node registration fails.
