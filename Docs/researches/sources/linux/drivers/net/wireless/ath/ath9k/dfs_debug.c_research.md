# Research: sources/linux/drivers/net/wireless/ath/ath9k/dfs_debug.c

## Purpose
`dfs_debug.c` exposes DFS detector diagnostics through debugfs: per-device pulse/radar counters, global detector pool stats, a magic reset write, and a manual radar simulation trigger.

## Important APIs/Data Structures
- Public API is `ath9k_dfs_init_debug()`.
- Static `dfs_pool_stats` caches `struct ath_dfs_pool_stats` returned by the active detector.
- Debugfs files are `dfs_stats` and `dfs_simulate_radar`.
- `DFS_STATS_RESET_MAGIC` (`0x80000000`) gates counter reset.

## Control Flow
- `read_file_dfs()` allocates an output buffer, prints hardware version and DFS capability, reports detector absence if none, otherwise fetches detector pool stats and formats pulse, radar, and pool counters.
- `write_file_dfs()` parses an integer and resets `sc->debug.stats.dfs_stats` only when the magic value is written.
- `write_file_simulate_radar()` calls `ieee80211_radar_detected()` regardless of input content.
- Init creates read-only stats and write-only simulation files under `sc->debug.debugfs_phy`.

## Dependencies
- Depends on Linux debugfs/export APIs, `ath9k.h`, `dfs_debug.h`, and `../dfs_pattern_detector.h`.
- Uses stats fields defined in `dfs_debug.h` and detector callbacks from the DFS pattern detector.

## Integration Points
- `debug.c` calls `ath9k_dfs_init_debug()` during ath9k debugfs initialization.
- `dfs.c` increments the counters displayed here.
- mac80211 radar notification is exposed manually for testing via `dfs_simulate_radar`.

## Risks
- `dfs_simulate_radar` can trigger regulatory radar handling without actual radar.
- The stats file is created with mode `0400`, while the file ops include a write handler; write access depends on debugfs permissions.
- Fixed 8000-byte buffer could truncate if detector output grows.

## Test/Build Signals
- Built under `CONFIG_ATH9K_DFS_DEBUGFS`.
- Runtime signals include readable `dfs_stats`, counter reset with the magic value if writable, and radar event notification when writing `dfs_simulate_radar`.
