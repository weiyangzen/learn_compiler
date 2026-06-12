# Research: sources/linux/drivers/net/ethernet/apm/xgene-v2/ethtool.c

## Purpose
- This file implements the v2 driver's ethtool support for driver identity, link settings, software counters, and MAC hardware counters.
- It exposes both `xge_pdata.stats` and extended MAC counters through the standard ethtool stats string/data interfaces.

## Important APIs/Data Structures
- `gstrings_stats` maps software stats names to offsets inside `struct xge_pdata`.
- `gstrings_extd_stats` maps extended counter names to MAC statistic register addresses defined in `ethtool.h`.
- `xge_set_ethtool_ops()` installs `xge_ethtool_ops`, which implements drvinfo, link, stats strings/counts/data, and PHY-backed link ksettings get/set.

## Control Flow
- Probe calls `xge_set_ethtool_ops()` after resource discovery.
- When ethtool asks for stats, `xge_get_ethtool_stats()` reads software stats by offset, calls `xge_mac_get_extd_stats()` to accumulate hardware counter registers, then appends the stored extended values.
- Link settings requests pass through to `phy_ethtool_ksettings_get()` and `phy_ethtool_ksettings_set()` when `ndev->phydev` is present.

## Dependencies
- Depends on `main.h`, `xge_pdata`, `xge_stats`, `xge_rd_csr()`, and the hardware counter address definitions in `ethtool.h`.
- Uses Linux ethtool and PHY helper APIs.

## Integration Points
- Integrates with `main.c` software stats updated in TX/RX paths.
- Integrates with `mdio.c` because link ksettings require a connected PHY device.
- Uses MAC statistic registers through the common CSR read helper.

## Risks
- Extended stats are accumulated in a static global array, so values are not per-netdev if multiple instances exist.
- Offset-based software stat reads depend on `struct xge_pdata` layout and all listed fields being `u64` sized.
- Missing `phydev` returns `-ENODEV` for link settings, so PHY attach failures reduce ethtool functionality.

## Test/Build Signals
- Build signal is the presence of `.get_ethtool_stats`, `.get_strings`, `.get_sset_count`, and link ksettings callbacks in `xge_ethtool_ops`.
- Runtime signals are `ethtool -S` showing software plus extended MAC counters and `ethtool` link settings calls passing through to PHYLIB.
