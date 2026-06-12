# Research: sources/linux/drivers/net/ethernet/freescale/dpaa/dpaa_ethtool.c

## Purpose
This file implements ethtool operations for the original DPAA Ethernet driver, covering link settings, pause control, debug message levels, driver info, per-CPU/global stats, RX hash fields, timestamp capabilities, interrupt coalescing, and MAC statistic passthroughs.

## Important APIs/Data Structures
- `dpaa_stats_percpu` and `dpaa_stats_global` define ethtool string names for driver-specific statistics.
- `copy_stats()` lays out per-CPU values plus a total column.
- `dpaa_get_ethtool_stats()` aggregates per-CPU net stats, RX error counters, ERN counters, BMan pool counts, and congestion counters.
- `dpaa_get_rxfh_fields()` and `dpaa_set_rxfh_fields()` expose FMan keygen hash enablement.
- `dpaa_get_coalesce()` and `dpaa_set_coalesce()` read/update QMan portal interrupt period and threshold.
- `dpaa_ethtool_ops` is the exported operation table used by `dpaa_eth.c`.

## Control Flow
Ethtool requests dispatch through `dpaa_ethtool_ops`. Link and pause operations delegate to phylink. Stats reads iterate online CPUs, aggregate per-CPU driver data, query BMan/QMan state, and format string names in the same order. Hash configuration toggles FMan keygen hashing. Coalesce set snapshots current portal settings, applies the requested period/threshold to each online affine QMan portal, and reverts already-updated portals if a later update fails. Timestamp info walks device tree relationships to find the QorIQ PTP device and reports supported hardware timestamp modes.

## Dependencies
The file depends on `dpaa_priv`, FMan MAC/port helpers, QMan portal APIs, phylink ethtool helpers, OF platform lookup, QorIQ PTP state, and the standard ethtool/netdevice APIs.

## Integration Points
`dpaa_eth.c` assigns `net_dev->ethtool_ops = &dpaa_ethtool_ops`. The main RX/TX paths update the counters consumed here. MAC-specific statistic callbacks are invoked when present on `mac_device`.

## Risks
- The stats layout depends on exact ordering agreement between `get_sset_count()`, `get_strings()`, and `get_ethtool_stats()`.
- Coalesce updates affect all online QMan affine portals and must correctly revert partial failure.
- `num_online_cpus()` drives ethtool stat count, so hotplug can alter output size between calls.
- Timestamp PHC lookup depends on expected device tree `ptimer-handle` topology.

## Test/Build Signals
Runtime signals include working `ethtool -i`, link settings, pause get/set, `ethtool -S` with per-CPU and global counters, hash field toggles, coalesce get/set, and timestamp info showing a PHC index when a PTP timer is present.
