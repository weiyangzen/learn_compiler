# Research: sources/linux/drivers/net/ethernet/hisilicon/hibmcge/hbg_ethtool.c

## Purpose
Implements ethtool operations for HIBMCGE, including register dump, pause settings, dedicated reset, standard string stats, pause/MAC/control/RMON statistics, and PHY link settings delegation.

## Important APIs/Data Structures
Exports `hbg_ethtool_set_ops` and `hbg_update_stats`. Uses `struct hbg_ethtool_stats`, `struct hbg_reg_info`, stats mapping arrays, register dump arrays, RMON ranges, and `struct ethtool_ops hbg_ethtool_ops`.

## Control Flow
Stats update skips while reset is active, then accumulates register-backed counters into `priv->stats`. Ettool callbacks read cached stats after update, translate them into standard ethtool structures, expose string stats from the primary stats array, dump selected spec/MDIO/GMAC/PCU registers, and apply pause settings through PHY and MAC pause register helpers. Dedicated reset calls `hbg_reset`.

## Dependencies
Depends on ethtool, PHY ethtool helpers, rtnetlink context for reset callers, `hbg_hw` register/pause helpers, `hbg_err` reset, and stats offset macros from `hbg_ethtool.h`.

## Integration Points
Installed by `hbg_probe` after netdev setup. It is the userspace management interface for diagnostics, stats, pause control, and reset.

## Risks
Hardware counters appear to be accumulated from u32 registers; polling cadence matters to avoid overflow. Register dump offsets are adjusted by type-specific bases, so incorrect table classification makes dumps confusing. Pause autoneg state is split between PHY and saved user settings.

## Test/Build Signals
Signals include `ethtool -S`, `--show-pause`, `--set-pause`, `--register-dump`, standard MAC/RMON stats queries, and `ethtool --reset dedicated` succeeding when the device is down.
