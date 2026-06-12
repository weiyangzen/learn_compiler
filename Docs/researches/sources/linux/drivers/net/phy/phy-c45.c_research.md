# Research: sources/linux/drivers/net/phy/phy-c45.c

## Purpose
`phy-c45.c` implements generic Clause 45 PHY support for phylib. It provides reusable PMA/PMD, autonegotiation, link status, EEE, PLCA, loopback, cable-test, and SQI helpers used by many specific PHY drivers.

## Important APIs/data structures
The file exports many generic helpers, including `genphy_c45_pma_resume()`, `genphy_c45_pma_suspend()`, `genphy_c45_pma_setup_forced()`, `genphy_c45_an_config_aneg()`, `genphy_c45_an_disable_aneg()`, `genphy_c45_restart_aneg()`, `genphy_c45_check_and_restart_aneg()`, `genphy_c45_aneg_done()`, `genphy_c45_read_link()`, `genphy_c45_read_lpa()`, `genphy_c45_read_pma()`, `genphy_c45_read_status()`, `genphy_c45_config_aneg()`, `genphy_c45_loopback()`, PLCA getters/setters, EEE ethtool helpers, OATC14 cable-test helpers, and OATC14 SQI helpers. It stores cached BASE-T1 extended ability in `phydev->pma_extable` and uses `phydev` fields for speed, duplex, pause, master/slave state, EEE state, PLCA state, and SQI capability.

## Control flow
Capability detection reads PMA/PMD status and extended ability registers, optionally including BASE-T1, 2.5G/5G, and EEE capabilities. Autoneg setup intersects advertised and supported linkmodes, programs EEE advertisements, branches to BASE-T1-specific advertisement when applicable, writes normal AN and 10GBASE-T advertisements otherwise, and restarts AN only when needed. Forced setup programs PMA speed/type registers, handles BASE-T1 master/slave and strap bits, then disables autoneg. Status reads combine AN/PMA link state, resolve link partner abilities for autoneg links, or read PMA speed for forced links. PLCA helpers read/write Open Alliance TC14 registers, respecting `-1` sentinel fields for partial configuration. OATC14 cable test helpers check diagnostic capability, start tests, poll valid result bits, translate result codes, clear control bits, and expose SQI/SQI+ values after capability discovery.

## Dependencies
The file depends on Linux phylib, MDIO/MII definitions, ethtool and ethtool netlink APIs, `mdio-open-alliance.h`, and `phylib-internal.h`. Specific drivers in this work item call these helpers directly, including `mxl-gpy.c`, `ncn26000.c`, and `nxp-c45-tja11xx.c`.

## Integration points
Exports are consumed by PHY drivers as `phy_driver` callbacks or helper calls. Ettool integration appears through EEE, cable-test, PLCA, and SQI data paths. BASE-T1 and OATC14 support provides shared implementation for automotive and 10BASE-T1S drivers. PM suspend/resume and loopback helpers can be installed directly in driver tables.

## Risks
Generic helpers must handle both normal Clause 45 and BASE-T1 register layouts; incorrect `genphy_c45_baset1_able()` caching or register selection can break multiple drivers. `genphy_c45_pma_setup_forced()` rejects half duplex, so drivers needing half-duplex must use another path. PLCA setters rely on callers using `-1` sentinel values correctly and do limited range checking before writes. EEE advertisement writes are intentionally skipped with autoneg disabled to avoid disturbing some PHYs, so drivers must not assume forced-mode EEE programming. OATC14 SQI capability is cached in `phydev`, which can become stale after reset unless the surrounding stack clears it.

## Test/build signals
Build signals include successful export symbol linkage for drivers using C45 helpers. Runtime validation should cover C45 capability discovery, autoneg restart decisions, forced speeds, BASE-T1 master/slave settings, link partner advertisement parsing, EEE get/set and active state, PLCA get/set/status, OATC14 cable-test start/status, SQI/SQI+ max and current values, PM suspend/resume, and loopback behavior.
