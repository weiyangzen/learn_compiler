# Research: sources/linux/drivers/net/ethernet/ti/icssg/icssg_ethtool.c

## Purpose
`icssg_ethtool.c` exposes ICSSG netdev information, PHY settings, EEE, timestamping capabilities, statistics, RMON counters, channel counts, and interrupt coalescing through `struct ethtool_ops`.

## Important APIs and Data Structures
The exported object is `icssg_ethtool_ops`. Internal handlers include `emac_get_drvinfo()`, message-level get/set, link ksettings get/set, EEE get/set, `emac_get_sset_count()`, `emac_get_strings()`, `emac_get_ethtool_stats()`, `emac_get_ts_info()`, channel get/set helpers, RMON reporting, and coalesce get/set helpers.

It uses `struct prueth_emac`, `struct prueth_tx_chn`, statistic tables from `icssg_stats.h`, `struct ethtool_channels`, `struct ethtool_coalesce`, `struct kernel_ethtool_ts_info`, and `struct ethtool_rmon_stats`.

## Control Flow
Stats string and data paths filter out `standard_stats` MIIG counters because standard netdev stats are exposed elsewhere, then optionally append PA firmware stats when `prueth->pa_stats` exists. `emac_get_ethtool_stats()` refreshes hardware counters before copying accumulated values.

Channel setting is allowed only while the interface is down. SR1 presents a single user data TX channel even though it internally keeps an extra management channel, so set/get adjust `tx_ch_num` by one. Coalescing setters clamp nonzero RX/TX usec values to `ICSSG_MIN_COALESCE_USECS` and store nanosecond pacing values in `emac` or per-TX-channel state.

## Dependencies
This file depends on the PHY library for link, EEE, and autonegotiation reset helpers; on ICSSG statistics tables and update functions; on IEP PTP support for PHC index; and on netdev state to reject queue-count changes while running.

## Integration Points
`prueth_netdev_init()` in both non-SR1 and SR1 drivers assigns `ndev->ethtool_ops = &icssg_ethtool_ops`. Queue count changes affect DMA channel creation in `emac_ndo_open()`. Coalescing values are consumed by RX/TX hrtimer paths in the common data path. Timestamp capability reporting aligns with the netdev hardware timestamp get/set operations declared in `icssg_prueth.h`.

## Risks
`emac_get_stat_by_name()` returns `int`, while accumulated counters are `u64`; RMON values can truncate if counters exceed signed integer range. SR1 queue-count adjustment is subtle: user-visible `tx_count` excludes the management channel, but internal `tx_ch_num` includes it. Coalescing setters mutate the caller-provided `coal` minimum values and only program driver pacing state, so tests should verify actual interrupt behavior.

## Test and Build Signals
Build signals are use of `icssg_ethtool_ops` from both driver variants. Runtime checks include `ethtool -i`, `ethtool -k`, `ethtool -S`, `ethtool --show-eee`, `ethtool -c/-C`, `ethtool -l/-L`, `ethtool --show-priv-flags` where applicable, and RMON output. Queue changes should be tested down/up, including SR1's single user TX queue behavior.
