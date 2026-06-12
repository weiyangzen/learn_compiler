# Research: sources/linux/drivers/net/ethernet/ti/icssg/icssg_stats.c

## Purpose
`icssg_stats.c` accumulates ICSSG hardware statistics from MII_G_RT and optional PA statistics registers into per-port `struct prueth_emac` software counters, and provides a delayed work handler plus name lookup for ethtool/RMON paths.

## Important APIs and Data Structures
Main APIs are `emac_update_hardware_stats()`, exported `icssg_stats_work_handler()`, and `emac_get_stat_by_name()`. It uses `stats_base[]`, `icssg_all_miig_stats[]`, `icssg_all_pa_stats[]`, `emac->stats[]`, `emac->pa_stats[]`, and `prueth->stats_lock`.

## Control Flow
`emac_update_hardware_stats()` locks `stats_lock`, selects the per-slice MIIG stats base, iterates all MIIG stats, reads each hardware register, writes the same value back to clear it, and adds the delta to `emac->stats`. In MII mode, TX statistic offsets are read from the opposite slice because TX lines are swapped internally. TX byte counters are adjusted by subtracting `tx_packets * 8`, compensating for firmware-counted overhead. Optional PA stats are read from `prueth->pa_stats` with a slice stride and accumulated without clearing in this file.

`icssg_stats_work_handler()` updates hardware stats and reschedules itself based on link speed using the 1G time limit constant. `emac_get_stat_by_name()` linearly searches MIIG then optional PA stat tables and returns the matching accumulated counter or `-EINVAL`.

## Dependencies
The file depends on `icssg_prueth.h`, `icssg_stats.h`, `regmap`, PHY interface mode, and firmware/stat register layout constants. It expects callers to initialize `stats_work`, `stats_lock`, and `pa_stats`.

## Integration Points
Both main drivers initialize `stats_work` with `icssg_stats_work_handler()` and queue/cancel it in open/stop. `icssg_ethtool.c` invokes `emac_update_hardware_stats()` and `emac_get_stat_by_name()` for ethtool and RMON reporting. Netdev standard stats are collected through common helpers declared in `icssg_prueth.h`.

## Risks
`emac_get_stat_by_name()` returns `int` despite counters being `u64`, so large counters can truncate. PA stats accumulation does not clear the source registers here; if hardware registers are cumulative rather than delta, software counters can overcount. The work reschedule expression divides by `emac->speed`, so speed must never be zero when the work runs. The MII TX base swap mutates `base` inside the loop and relies on the offset range condition for correctness.

## Test and Build Signals
Runtime tests include ethtool stats under RX/TX traffic, MII mode TX counter correctness per port, PA stats availability when the regmap exists, RMON bucket values, stop/start cancellation of delayed work, and counter behavior over long traffic runs.
