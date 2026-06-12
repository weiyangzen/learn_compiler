# Research: sources/linux/drivers/net/ethernet/amd/xgbe/xgbe-ethtool.c

## Purpose
This file exposes the AMD XGBE driver's user-facing ethtool control surface. It reports driver/MMC/extended/per-queue statistics, link settings, pause settings, coalescing, RSS, timestamp capabilities, module EEPROM access, descriptor ring sizing, channel counts, and offline self-tests through a single `struct ethtool_ops`.

## Important APIs and Data Structures
- `struct xgbe_stats` describes an ethtool statistic name, size, and byte offset inside `struct xgbe_prv_data`.
- `xgbe_gstring_stats[]` maps MMC counters from `struct xgbe_mmc_stats` and software counters from `struct xgbe_ext_stats` to ethtool stat strings.
- `xgbe_ethtool_ops` is the exported operation table returned by `xgbe_get_ethtool_ops()`.
- Link-mode state lives in `pdata->phy.lks`, while active link state is mirrored in `pdata->phy.speed`, `pdata->phy.duplex`, `pdata->phy.autoneg`, and pause fields.
- RSS uses `pdata->rss_key`, `pdata->rss_table`, and `pdata->hw_if.set_rss_*()` callbacks.

## Control Flow
Stats flow starts in `xgbe_get_strings()`, `xgbe_get_sset_count()`, and `xgbe_get_ethtool_stats()`: the driver reports fixed stats, then appends two counters per Tx ring and two per Rx ring. `xgbe_get_ethtool_stats()` first calls `pdata->hw_if.read_mmc_stats()` so hardware counters are fresh before walking the offset table.

Link and pause setters validate ethtool input, update `pdata->phy` plus advertising masks, and call `pdata->phy_if.phy_config_aneg()` when the netdev is running. Coalescing converts requested Rx usecs into RIWT ticks with hardware callbacks, validates descriptor/count bounds, rounds Tx coalescing to jiffy granularity, then reprograms hardware coalescing. Ring and channel setters validate ranges, stage the new counts, and trigger `xgbe_restart_dev()` or `xgbe_full_restart_dev()`.

## Dependencies
The file depends on Linux ethtool, netdevice, PHY, PTP timestamp, and netlink extack APIs. It depends heavily on driver-private callback tables: `pdata->hw_if` for MMC/RSS/coalescing and `pdata->phy_if` for autonegotiation and module EEPROM access. Offline self-test strings and execution are delegated to `xgbe-selftest.c`.

## Integration Points
- Installed on the netdev by `xgbe_config_netdev()` through `netdev->ethtool_ops = xgbe_get_ethtool_ops()`.
- Calls timestamp configuration helpers exposed by `xgbe-hwtstamp.c` indirectly through hwtstamp netdev APIs and reports PHC capabilities through `xgbe_get_ts_info()`.
- Delegates SFP module info/EEPROM to `pdata->phy_if.module_info()` and `pdata->phy_if.module_eeprom()`, which are backed by the generic MDIO layer and PHY implementation.
- Channel and ring changes integrate with the device restart paths in the broader driver.

## Risks
Stats offsets assume every listed statistic can be read as `u64`; changing stat field types or layout without updating `xgbe_stats` risks bogus output. Channel/ring changes cause device restarts and must stay synchronized with IRQ availability, hardware queue limits, and descriptor power-of-two constraints. Pause and link settings update advertisement state before invoking PHY reconfiguration, so failed reconfiguration may leave software state ahead of hardware. RSS setter correctness depends on hardware callback validation.

## Test and Build Signals
Build coverage requires `struct ethtool_ops` signatures to match the target kernel, especially coalesce/RSS/ringparam callback forms. Runtime signals include `ethtool -S`, `ethtool -k/-c/-C/-g/-G/-l/-L`, link-mode changes with autoneg enabled/disabled, RSS indirection/key changes, module EEPROM reads on SFP ports, and offline `ethtool -t` self-tests.
