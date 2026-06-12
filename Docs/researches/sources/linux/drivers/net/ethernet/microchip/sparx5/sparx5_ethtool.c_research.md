# Research: sources/linux/drivers/net/ethernet/microchip/sparx5/sparx5_ethtool.c

## Purpose
This file provides Sparx5 ethtool operations and statistics maintenance. It reads and accumulates hardware counters, exposes ethtool string/data sets, fills standard `rtnl_link_stats64`, reports grouped PHY/MAC/RMON statistics, delegates link and pause settings to phylink, exposes timestamping capabilities, and runs a periodic stats workqueue.

## Important APIs/Data Structures
- `enum sparx5_stats_entry` defines internal counter indexes.
- `sparx5_stats_layout[]` defines ethtool-visible private statistic names.
- `sparx5_update_counter()` extends wrapping 32-bit hardware counter reads into 64-bit software counters.
- `sparx5_ethtool_ops` is the exported operation table.
- `sparx5_stats_init()` allocates `sparx5->stats`, configures hardware counter sources, and starts delayed stats polling.
- `sparx5_get_stats64()` maps internal counters into standard netdev statistics.

## Control Flow
Stats initialization allocates a per-port counter array sized by `n_ports_all * spx5_stats_count`, initializes queue-stat locking, configures global and per-port counter selectors, creates a single-thread workqueue, and schedules periodic updates. The workqueue walks active ports and updates device/ASM counters, analyzer counters, and queue-system counters.

Ettool private stat requests return the number of private stats, copy names from `sparx5_stats_layout[]`, refresh selected counters for the requested port, and copy counter values into the ethtool buffer. Standard stats64 reads aggregate already-maintained counters into Linux netdev fields. Link settings and pause parameters pass through phylink. Timestamp info reports PHC-backed hardware timestamping when available.

## Dependencies
- Linux ethtool API and timestamping structures.
- Common Sparx5 register headers, port structures, phylink handles, PTP/PHC state, and device/ASM target helpers.
- Workqueue, mutex, and device-managed allocation APIs.
- Hardware counter register definitions for DEV, ASM, ANA_AC, and XQS blocks.

## Integration Points
- Netdev setup assigns `sparx5_ethtool_ops` to each port.
- `sparx5_get_stats64()` is used by netdev stats reporting outside ethtool.
- PTP initialization determines whether `get_ts_info` reports PHC hardware timestamping.
- Queue, analyzer, MAC, and PHY hardware blocks supply the underlying counters.

## Risks
- Counter accumulation assumes periodic reads before 32-bit counters wrap too far; missed workqueue intervals can lose wrap information.
- Stats paths choose DEV versus ASM counters based on port mode; incorrect mode classification reads the wrong block.
- Workqueue teardown must run after stats initialization; `sparx5_stats_deinit()` assumes queue and lock were created.
- `get_ts_info()` has different fallback behavior for Sparx5 with no PTP versus non-Sparx5 variants.

## Test/Build Signals
- Build is part of the base Sparx5 driver.
- Runtime tests should run `ethtool -S`, standard `ip -s link`, link setting get/set, pause get/set, and `ethtool -T`.
- Traffic tests should validate RX/TX packet, byte, error, drop, RMON, and queue counters under wrapping and repeated polling.
- PTP tests should verify reported PHC index and timestamping flags with and without PTP clock registration.
