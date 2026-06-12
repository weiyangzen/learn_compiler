# Research: sources/linux/net/mac80211/debugfs.c

## Purpose
`debugfs.c` creates PHY-level mac80211 debugfs files under the wiphy debugfs directory. It exposes read-only hardware/configuration state, mutable queue and airtime/AQL tuning knobs, hardware flag diagnostics, pending queue information, optional reset testing, and driver statistics.

## Important APIs/Data Structures
`debugfs_hw_add()` is the main entry point. `mac80211_format_buffer()` is a shared helper for small formatted debugfs reads and is reused by other debugfs files. The file operates on `struct ieee80211_local`, especially `local->fq`, AQL arrays, `airtime_flags`, `force_tx_status`, `hw.flags`, pending queues, and `struct ieee80211_low_level_stats`.

## Control Flow
Initialization checks `local->hw.wiphy->debugfsdir`, creates a `keys` subdirectory, registers PHY files, then creates a `statistics` subdirectory. Reads generally format a snapshot into stack or allocated buffers and call `simple_read_from_buffer()`. Writes parse bounded user input, validate simple ranges, and update local state. AQL limit writes also walk `local->sta_list` under the wiphy guard and update stations that still use the old global limits. Device-stat files call `drv_get_stats()` under the wiphy lock.

## Dependencies
The file depends on Linux debugfs, rtnetlink for the PM reset path, vmalloc/slab helpers, `driver-ops.h` for `drv_get_stats()`, and mac80211 queue/airtime internals. Optional files depend on `CONFIG_PM` and `CONFIG_MAC80211_DEBUG_COUNTERS`.

## Integration Points
`debugfs_hw_add()` is called when mac80211 registers PHY debugfs. Key debugfs code uses `local->debugfs.keys` created here. Driver statistics are integrated via `get_stats`. The reset file exercises suspend/resume and can trigger `cfg80211_shutdown_all_interfaces()` on resume failure.

## Risks
Writable debugfs knobs mutate live scheduler and AQL state, so invalid parsing or missing locking can affect traffic behavior. `hwflags_write()` toggles only the strict flag and has a counterintuitive `strict=0` path that sets `IEEE80211_HW_STRICT`; maintainers should verify intended semantics before extending it. The static hardware flag name table is guarded by `BUILD_BUG_ON`, requiring updates whenever `NUM_IEEE80211_HW_FLAGS` changes.

## Test/Build Signals
Build with `CONFIG_MAC80211_DEBUGFS`, optionally `CONFIG_PM` and `CONFIG_MAC80211_DEBUG_COUNTERS`. Runtime signals include populated PHY debugfs files, readable AQL/AQM stats, successful bounded writes to AQL and airtime flags, `drv_get_stats()` failures propagating as read errors, and no buffer overflow warnings from formatted output.
