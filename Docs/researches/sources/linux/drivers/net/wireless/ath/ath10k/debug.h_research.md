# Research: sources/linux/drivers/net/wireless/ath/ath10k/debug.h

## Purpose

`debug.h` declares ath10k diagnostic logging, debug masks, packet log definitions, debugfs/statistics APIs, station-debug hooks, and conditional no-op stubs for builds without debugfs or debug logging. It is the compile-time boundary that lets core, MAC, WMI, HTT, and bus code call diagnostics without directly depending on debugfs implementation details.

## Important APIs and Data Structures

- `enum ath10k_debug_mask` defines bitmasks for PCI, WMI, HTC, HTT, MAC, boot, dumps, management, data, BMI, regulatory, testmode, bus-specific categories, QMI, station logging, and `ATH10K_DBG_ANY`.
- `enum ath10k_pktlog_filter`, `enum ath10k_dbg_aggr_mode`, and `enum ath_pktlog_type` define packet logging controls and packet log event classification.
- `struct ath10k_pktlog_hdr` is the packed packet log header with flags, missed count, log type, payload size, timestamp, and trailing payload.
- Constants include `ATH10K_FW_STATS_BUF_SIZE`, `ATH10K_TX_POWER_MAX_VAL`, and `ATH10K_TX_POWER_MIN_VAL`.
- Logging APIs are `ath10k_info()`, `ath10k_err()`, `ath10k_warn()`, `__ath10k_dbg()`, `ath10k_dbg_dump()`, and the `ath10k_dbg()` macro.
- Debugfs lifecycle and data APIs include `ath10k_debug_start()`, `ath10k_debug_stop()`, create/destroy/register/unregister, firmware stats processing/request, TPC stats processing, dbglog add, ethtool stats hooks, and inline getters for firmware dbglog mask/level and extended TX stats.
- `ATH10K_DFS_STAT_INC()` increments DFS counters only when debugfs support is compiled in.
- mac80211 debugfs hooks update station RX duration and TID statistics when `CONFIG_MAC80211_DEBUGFS` is enabled.

## Control Flow

When `CONFIG_ATH10K_DEBUGFS` is enabled, this header exposes real debug lifecycle and stats functions implemented in `debug.c`. When it is disabled, inline stubs return success, zero, or free passed TPC buffers so callers can remain mostly unconditional.

When `CONFIG_MAC80211_DEBUGFS` is enabled, station debug hooks are declared. Otherwise they compile to empty inline functions. This allows RX/WMI paths to report station details only in debug builds.

When `CONFIG_ATH10K_DEBUG` is enabled, `__ath10k_dbg()` and `ath10k_dbg_dump()` are real logging helpers. Otherwise they compile to no-ops. The public `ath10k_dbg()` macro avoids calling `__ath10k_dbg()` unless the requested debug mask is enabled or the debug tracepoint is active.

## Dependencies

The header includes `linux/types.h` and `trace.h`, and it relies on forward declarations/types provided by other ath10k and mac80211 headers included before or through `core.h`. The implementation side depends on debugfs, WMI, HIF, ethtool, and trace infrastructure, but this header abstracts those dependencies for most callers.

## Integration Points

- `core.c` defines `ath10k_debug_mask`, uses `ath10k_dbg()` throughout boot/calibration/recovery paths, and calls debug lifecycle APIs.
- WMI/HTT/MAC paths call firmware stats, TPC stats, station stats, pktlog, and debug dump helpers.
- `debug.c` implements the real APIs and debugfs file operations under the corresponding Kconfig symbols.
- Tracepoint integration comes through `trace_ath10k_log_dbg_enabled()` in the `ath10k_dbg()` macro and trace helpers used by the implementations.
- DFS code uses `ATH10K_DFS_STAT_INC()` without needing its own debugfs guards.

## Risks

- Debug masks are ABI-like for module parameter users and troubleshooting documentation; changing values can break established debug workflows.
- The `ath10k_dbg()` macro intentionally avoids function-call overhead unless masks or tracepoints are active. Adding side-effecting arguments to debug calls remains unsafe because arguments are skipped when logging is disabled.
- Stubs must preserve ownership expectations. For example, the no-debugfs TPC processing stubs free passed buffers so callers do not leak memory.
- Function availability varies by Kconfig. New callers should use the declarations/stubs here rather than open-coding `#ifdef` logic inconsistently.
- Packet log header layout is packed and consumed by firmware/tooling paths; layout changes require compatibility review.

## Test and Build Signals

- Build matrices should include `CONFIG_ATH10K_DEBUGFS=y/n`, `CONFIG_ATH10K_DEBUG=y/n`, and `CONFIG_MAC80211_DEBUGFS=y/n` to verify real and stubbed paths.
- Static checks should flag side effects inside `ath10k_dbg()` arguments because they may not execute.
- Runtime tests with debug enabled should confirm mask-gated debug messages and tracepoint-driven logging both reach `__ath10k_dbg()`.
- Memory-ownership tests should verify TPC stats buffers are freed in no-debugfs builds and retained/managed by debug storage in debugfs builds.
- Packet log consumers should validate `struct ath10k_pktlog_hdr` size and field endian assumptions.
