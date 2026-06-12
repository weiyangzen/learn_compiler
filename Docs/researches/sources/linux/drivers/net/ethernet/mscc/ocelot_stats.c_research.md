# Research: sources/linux/drivers/net/ethernet/mscc/ocelot_stats.c

## Purpose

This file maintains 64-bit software statistics for Ocelot ports from 32-bit hardware counters and exposes them through ethtool string stats, standard rtnl link stats, pause/RMON/802.3 MAC/PHY/MM stats, and timestamp stats.

## Important APIs/Data Structures

- `enum ocelot_stat` lists all supported hardware/statistical counters, including MM and PMAC counters.
- `struct ocelot_stat_layout` maps each counter to an Ocelot register and optional ethtool string name.
- `ocelot_stats_layout` and `ocelot_mm_stats_layout` select counter sets depending on `ocelot->mm_supported`.
- `struct ocelot_stats_region` groups contiguous hardware counters for efficient bulk reads.
- Exported APIs include `ocelot_get_strings()`, `ocelot_get_sset_count()`, `ocelot_get_ethtool_stats()`, all standard ethtool stats getters, `ocelot_port_get_stats64()`, `ocelot_stats_init()`, and `ocelot_stats_deinit()`.

## Control Flow

Initialization allocates the per-port `u64` stats array, optional per-port timestamp stats, creates a single-threaded stats workqueue, initializes locks, prepares contiguous counter regions, and starts delayed polling. Region preparation walks the layout, verifies register address order, creates a new region for non-contiguous counters, and allocates a read buffer per region.

The delayed work iterates ports, selects the hardware stats view with `SYS_STAT_CFG`, bulk reads each region, and transfers 32-bit values into the software `u64` array with wraparound handling. On-demand ethtool getters run the same update path for a single port before copying requested views. Standard stats are composed from relevant counter sums, while aggregate PMAC/EMAC views delegate to ethtool aggregation helpers.

Timestamp stats are read with `u64_stats_fetch_begin/retry` because they are updated from timestamping paths rather than the hardware counter polling path.

## Dependencies

The file depends on `ocelot.h`, Linux ethtool netlink stats structures, spinlocks, mutexes, workqueues, Ocelot SYS counter registers, and optional device ops such as `update_stats()` and `port_to_netdev()`.

## Integration Points

`ocelot_net.c` wires these functions into netdev and ethtool operations. `ocelot_mm.c` controls whether MM/PMAC counters are meaningful. `ocelot_ptp.c` updates per-port timestamp stats that are reported here.

## Risks

The enum order must match increasing hardware register order for bulk regions; the code warns if this assumption breaks. Stats transfer is protected by `stat_view_lock` and `stats_lock`, and callers must preserve that ordering. The source shows an extra closing brace in `ocelot_port_transfer_stats()` in this subset, which would be a compile risk in a normal build. Polling delay bounds wraparound safety for 32-bit counters under high traffic.

## Test/Build Signals

Build signals include ethtool stats structures and Ocelot SYS register mappings. Runtime signals include no "bulking broken" warnings, periodic stats work without read errors, monotonic 64-bit counters across 32-bit wraps, correct `ethtool -S` count/string alignment, standard `ip -s link` counters matching traffic, and timestamp/MM stats appearing only when enabled.
