# Research: sources/linux/drivers/net/wireless/ath/ath9k/dfs_debug.h

## Purpose
`dfs_debug.h` defines DFS debug statistic counters, the counter increment macro, debugfs init prototype or stub, and an external pool-stats declaration for DFS debug builds.

## Important APIs/Data Structures
- `struct ath_dfs_stats` tracks pulse totals, invalid/non-DFS pulses, detected pulses, datalen/RSSI/bandwidth discards, primary/extension/dual-channel pulse counts, processed pulses, and radar detections.
- `DFS_STAT_INC(sc, c)` increments a named DFS counter when `CONFIG_ATH9K_DFS_DEBUGFS` is enabled and compiles to no-op otherwise.
- Declares `ath9k_dfs_init_debug()` or provides an inline empty stub.
- Declares `extern struct ath_dfs_pool_stats global_dfs_pool_stats` for debugfs-enabled builds.

## Control Flow
- Compile-time config controls whether counters mutate and whether debug init has an implementation.

## Dependencies
- Includes `hw.h` and forward-declares `struct ath_softc`.
- Used by `dfs.c`, `dfs_debug.c`, and `debug.h`.

## Integration Points
- `struct ath_dfs_stats` is embedded in ath9k aggregate debug stats.
- DFS processing uses `DFS_STAT_INC()` without needing debugfs-specific conditionals.
- Debugfs setup and readers depend on these fields.

## Risks
- When debugfs is disabled, DFS processing counters vanish silently.
- Counter additions require updating `dfs_debug.c` output and any consumers.
- The extern pool-stats declaration must match the detector/debug implementation.

## Test/Build Signals
- Compile with `CONFIG_ATH9K_DFS_DEBUGFS` enabled and disabled.
- Runtime signals are DFS counter increments visible through debugfs.
