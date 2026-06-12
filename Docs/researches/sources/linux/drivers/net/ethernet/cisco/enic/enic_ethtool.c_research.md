# Research: sources/linux/drivers/net/ethernet/cisco/enic/enic_ethtool.c

## Purpose
This file implements ethtool operations for the Cisco enic driver. It reports driver and firmware information, link settings, ring parameters, statistics, message level, interrupt coalescing, RFS classifier rules, RSS hash configuration, timestamp capabilities, and channel counts.

## Important APIs/data structures
The main published object is `enic_ethtool_ops`, installed by `enic_set_ethtool_ops`. Statistic name/index tables are built with `struct enic_stat` and macros for vNIC TX/RX stats, generated stats, and per-RQ/per-WQ driver stats. Key functions include `enic_get_ksettings`, `enic_get_drvinfo`, `enic_get_strings`, `enic_get_ringparam`, `enic_set_ringparam`, `enic_get_sset_count`, `enic_get_ethtool_stats`, `enic_get_coalesce`, `enic_set_coalesce`, `enic_get_rxnfc`, `enic_get_rx_ring_count`, RSS key/hash helpers, timestamp info, and channel reporting.

## Control flow
Link-settings reporting maps Cisco VIC subsystem IDs to supported media modes, then reports current speed/duplex from firmware when carrier is up. Ring parameter changes validate min/max/alignment, close the netdev if running, update config descriptor counts, free and reallocate vNIC resources, reinitialize resources, and reopen if needed. Stats retrieval dumps firmware stats through `enic_dev_stats_dump`, then appends driver-maintained generated/per-queue stats. Coalescing validates requested values against firmware max, handles TX coalescing only in MSI-X, updates RX adaptive/static ranges, and programs interrupt timers. RX NFC queries report RFS filter count, all filter IDs, or a specific TCP/UDP IPv4 rule by consulting the RFS hash table under lock. RSS operations expose a fixed key size, accept only Toeplitz/no-change hash functions, and call `__enic_set_rsskey`.

## Dependencies
This file depends on Linux ethtool, net timestamp, netdevice APIs, `enic.h`, `enic_dev.h`, `enic_clsf.h`, `enic_res.h`, `vnic_rss.h`, and `vnic_stats.h`. It depends on subsystem IDs from `enic.h` to describe media modes and on RFS state from classifier code.

## Integration points
`enic_main.c` calls `enic_set_ethtool_ops` during probe. Device-command wrappers in `enic_dev.c` supply firmware and statistics data. The classifier table maintained by `enic_clsf.c` backs RX NFC reporting. RSS key programming is implemented in `enic_main.c` through `__enic_set_rsskey`.

## Risks
Stats tables use `offsetof(...)/sizeof(u64)` and assume all referenced counters are 64-bit and layout-compatible. Ring parameter changes rebuild hardware resources and can disrupt traffic; error recovery restores descriptor counts but cannot undo all runtime side effects if reopen fails. Coalescing validation clamps high values but rejects inconsistent adaptive ranges. Media-mode support is a hard-coded subsystem ID map and can become stale for new hardware.

## Test/build signals
Build signals include successful compilation against current ethtool ops signatures. Runtime signals include `ethtool -i`, `-S`, `-g/-G`, `-c/-C`, `-x/-X`, `-k`, `-l`, and RX NFC queries returning coherent data, with descriptor counts aligned to groups of 32 and no resource leaks after ring resizing.
