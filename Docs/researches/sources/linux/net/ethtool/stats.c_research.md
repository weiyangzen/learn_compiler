# Research: sources/linux/net/ethtool/stats.c

## Purpose
Implements ethtool netlink standard statistics retrieval and exports helpers for aggregating MAC merge layer statistics. It covers ETH PHY, ETH MAC, ETH control, RMON, and PHY-device stats groups.

## Important APIs/Data Structures
- `struct stats_req_info` stores requested stats bitmask and MAC stats source.
- `struct stats_reply_data` groups `ethtool_eth_phy_stats`, `ethtool_eth_mac_stats`, `ethtool_eth_ctrl_stats`, `ethtool_rmon_stats`, and `ethtool_phy_stats`.
- String tables `stats_std_names`, `stats_eth_*_names`, `stats_rmon_names`, and `stats_phy_names` define userspace names.
- Exported aggregation helpers: `ethtool_aggregate_mac_stats()`, `ethtool_aggregate_phy_stats()`, `ethtool_aggregate_ctrl_stats()`, `ethtool_aggregate_pause_stats()`, and `ethtool_aggregate_rmon_stats()`.

## Control Flow
`stats_parse_request()` uses `ethnl_update_bitset()` to require at least one stats group and records the requested source. `stats_prepare_data()` resolves a PHY, enters ethtool ops, rejects EMAC/PMAC sources if MAC merge is unsupported, initializes all stats to `ETHTOOL_STAT_NOT_SET`, and calls PHY or driver statistic callbacks only for requested groups. `stats_reply_size()` estimates nested group/stat payload size. `stats_fill_reply()` emits source and requested groups, using `stat_put()` to skip unset counters and handle 64-bit alignment.

Aggregation helpers fetch EMAC and PMAC stats separately, initialize missing values to `ETHTOOL_STAT_NOT_SET`, and sum per-u64 fields through `ethtool_aggregate_stats()` so unset values do not poison available values.

## Dependencies
- PHY APIs `ethnl_req_get_phydev()` and `phy_ethtool_get_phy_stats()`.
- Driver callbacks: `get_eth_phy_stats`, `get_eth_mac_stats`, `get_eth_ctrl_stats`, `get_rmon_stats`, and `get_pause_stats`.
- Netlink bitset helpers and standard ethtool stats IDs.
- MAC merge support probe `__ethtool_dev_mm_supported()`.

## Integration Points
- Registered through `ethnl_stats_request_ops`.
- String tables are referenced by `strset.c` for stats string-set reporting.
- Aggregation helpers are exported for drivers that need aggregate MAC-merge statistics.

## Risks
- The implementation treats stat structs as arrays of `u64` for aggregation; layout changes must keep stats fields grouped and aligned as expected.
- `ETHTOOL_STAT_NOT_SET` sentinel handling is central; drivers must initialize unset counters correctly or userspace may see misleading zeroes.
- RMON histogram size estimates assume maximum buckets and paired RX/TX histograms.

## Test/Build Signals
- Build signal is ethtool netlink compilation and exported symbol linkage.
- Extack reports missing stats request and unsupported MAC merge layer source.
- No KUnit tests are defined in this file.
