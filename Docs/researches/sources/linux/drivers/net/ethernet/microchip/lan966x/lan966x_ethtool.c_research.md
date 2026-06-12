# Research: sources/linux/drivers/net/ethernet/microchip/lan966x/lan966x_ethtool.c

## Purpose
This file provides LAN966x ethtool operations and shared statistics aggregation. It exposes hardware counter strings, ethtool private stats, standard MAC/RMON stats, PHYLINK link settings, pause parameters, timestamp capabilities, and rtnl link stats.

## Important APIs/Data Structures
`lan966x_stats_layout` maps counter names to hardware offsets. `lan966x_ethtool_ops` registers get/set link settings, pause, string/stats, MAC/RMON stats, link state, and timestamp info callbacks. `lan966x_stats_get` is exported for netdev stats and TC action accounting. `lan966x_stats_init` allocates the counter array and periodic workqueue.

## Control Flow
`lan966x_stats_update` selects each port's hardware stat view, reads all counter offsets, and expands wrapping 32-bit counters into 64-bit totals under `stats_lock`. Ettool stats requests force an update before copying per-port values. The delayed worker periodically refreshes counters. Standard stats callbacks aggregate relevant raw counters into kernel MAC, RMON, and `rtnl_link_stats64` fields. Timestamp info reports PHC capabilities when PTP is available, otherwise falls back to generic support.

## Dependencies
It depends on `lan966x_main.h`, hardware SYS counter registers, PHYLINK ethtool helpers, PTP clock APIs, delayed workqueues, and ethtool standard stats structures.

## Integration Points
Netdev ops use `lan966x_stats_get` for `ndo_get_stats64`. TC police and mirror stats call the same function for deltas. Probe calls `lan966x_stats_init`, while remove/error paths cancel the worker and destroy the queue. Port setup assigns `lan966x_ethtool_ops`.

## Risks
Counter aggregation is complex and can double-count if indexes are wrong; for example MAC/RMON mappings mix regular and PMAC counters. The periodic worker must be cancelled before destroying its workqueue. Stats are cached between hardware polls, so consumers may see slightly stale values unless they trigger an update.

## Test/Build Signals
Build signals include ethtool standard stats API availability. Runtime validation includes `ethtool -S`, `ethtool --show-mm`-style standard stat consumers where applicable, `ip -s link`, link setting changes through PHYLINK, pause parameter changes, and correct `ethtool -T` output with and without PTP.
