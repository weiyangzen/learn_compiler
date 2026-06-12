# Research: sources/linux/drivers/net/wireless/ath/ath9k/debug.h

## Purpose
`debug.h` defines ath9k diagnostic structures, statistic macros, reset reason IDs, debugfs state, and prototypes or stubs for debug/stat APIs.

## Important APIs/Data Structures
- Macros `TX_STAT_INC`, `RX_STAT_INC`, `RESET_STAT_INC`, `ANT_STAT_INC`, and `ANT_LNA_INC` either increment debug counters or compile to no-ops depending on `CONFIG_ATH9K_DEBUGFS`.
- `enum ath_reset_type` enumerates user, hang, fatal, TX/RX DMA, calibration, MCI, beacon-stuck, and inactive reset causes.
- `struct ath_interrupt_stats`, `struct ath_tx_stats`, `struct ath_rx_rate_stats`, `struct ath_airtime_stats`, `struct ath_antenna_stats`, `struct ath_stats`, and `struct ath9k_debug` define debug state.
- Declares debug init/deinit, interrupt/TX/RX/statistic helpers, ethtool hooks, station debugfs hook, antenna stat hook, and sync-cause hook.

## Control Flow
- Compile-time control switches between real APIs and empty inline stubs for non-debugfs builds.
- Station RX rate statistics are separately controlled by `CONFIG_ATH9K_STATION_STATISTICS`.

## Dependencies
- Includes `hw.h` and `dfs_debug.h`; uses `struct ath_rx_stats` from common debug through includes.
- Implementations are split between `debug.c`, `debug_sta.c`, and DFS/common debug files.

## Integration Points
- Included by ath9k runtime paths that need low-cost diagnostic counter hooks.
- `struct ath_stats` aggregates common RX and DFS stats with ath9k-specific TX/interrupt/reset/antenna stats.
- Ettool and debugfs readers depend on field ordering and names.

## Risks
- Counter macros hide side effects behind compile-time config and can make behavior differ across builds.
- Adding reset types or stats requires updating debugfs output and ethtool mapping where applicable.
- Diagnostic counters are not exact synchronization primitives.

## Test/Build Signals
- Compile with debugfs enabled and disabled to validate real and stub APIs.
- Runtime signals include populated stats, reset cause counters, station debugfs presence when enabled, and ethtool stat consistency.
