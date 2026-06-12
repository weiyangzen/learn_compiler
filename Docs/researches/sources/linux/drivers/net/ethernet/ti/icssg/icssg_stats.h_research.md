# Research: sources/linux/drivers/net/ethernet/ti/icssg/icssg_stats.h

## Purpose
`icssg_stats.h` defines the MII_G and PA firmware statistics catalog used by ICSSG ethtool, RMON, and periodic stats accumulation.

## Important APIs and Data Structures
Important structures are `struct miig_stats_regs`, `struct icssg_miig_stats`, and `struct icssg_pa_stats`. Important arrays are `icssg_all_miig_stats[]` and `icssg_all_pa_stats[]`. Macros `ICSSG_MIIG_STATS()` and `ICSSG_PA_STATS()` build table entries. `STATS_TIME_LIMIT_1G_MS` defines the base polling interval.

## Control Flow
The header has no executable logic, but the `standard_stats` flag controls ethtool private-stat exposure. MIIG entries use `offsetof(struct miig_stats_regs, field)` as register offsets, so the structure order is the hardware register map. PA entries use offsets from `icssg_switch_map.h`.

## Dependencies
It includes `icssg_prueth.h`, which supplies Ethernet string lengths, PA stat offset constants, and driver stats count constants. It also relies on compile-time agreement between `ICSSG_NUM_MIIG_STATS`, `ICSSG_NUM_PA_STATS`, and the array contents.

## Integration Points
`icssg_stats.c` iterates both arrays to update counters. `icssg_ethtool.c` uses the same arrays to report string names, stat counts, raw values, and RMON buckets. PA stats are only exposed when `prueth->pa_stats` is available.

## Risks
Any mismatch between `struct miig_stats_regs` ordering and hardware registers corrupts all downstream stats. Count constants in `icssg_prueth.h` are not derived from these arrays, so adding/removing entries requires coordinated updates. Names are used by string lookup for RMON; renaming entries such as `rx_bucket1_frames` breaks `emac_get_rmon_stats()`.

## Test and Build Signals
Build signals include array use in stats and ethtool code. Runtime signals include correct `ethtool -S` count/string alignment, no memory overrun in `emac->stats` or `emac->pa_stats`, and valid RMON counters for the named bucket statistics.
