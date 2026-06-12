# Research: sources/linux/drivers/net/wireless/ath/ath10k/debug.c

## Purpose

`debug.c` implements ath10k logging wrappers, debug information printing, debugfs controls, firmware/HTT/TPC statistics collection, ethtool statistics, firmware crash simulation, register and target-memory access, packet logging controls, DFS debug hooks, Bluetooth coexistence controls, and low-level debug trace dumping. It is the driver’s main diagnostics and runtime-tuning surface when debugfs/debug tracing options are enabled.

## Important APIs and Data Structures

- Exported logging APIs are `ath10k_info()`, `ath10k_err()`, `ath10k_warn()`, and `ath10k_print_driver_info()`. They send messages to device logs and ath10k tracepoints.
- `ath10k_debug_print_hwfw_info()`, `ath10k_debug_print_board_info()`, and `ath10k_debug_print_boot_info()` summarize hardware, Kconfig, firmware features, board CRCs, WMI/HTT versions, calibration mode, station limits, raw mode, and crypto mode.
- Firmware statistics use `struct ath10k_fw_stats` lists in `ar->debug.fw_stats`, `fw_stats_complete`, and `fw_stats_done`. Helpers free pdev/vdev/peer/extended peer lists and reset state.
- Debugfs file operations cover `fw_stats`, `fw_reset_stats`, `wmi_services`, `simulate_fw_crash`, `reg_addr`, `reg_value`, `mem_value`, `chip_id`, `htt_stats_mask`, `htt_max_amsdu_ampdu`, `fw_dbglog`, `cal_data`, `nf_cal_period`, `ani_enable`, DFS files, `pktlog_filter`, `quiet_period`, `tpc_stats`, `btcoex`, peer stats controls, `fw_checksums`, `sta_tid_stats_mask`, `tpc_stats_final`, `warm_hw_reset`, `ps_state_enable`, and `reset_htt_stats`.
- TPC paths use `struct ath10k_tpc_stats`, `struct ath10k_tpc_stats_final`, `tpc_complete`, and a 1 MiB text buffer to request and render transmit power tables.
- HTT stats polling uses `ar->debug.htt_stats_mask`, `reset_htt_stats`, and delayed work scheduled on `ar->workqueue`.
- Under `CONFIG_ATH10K_DEBUG`, `__ath10k_dbg()` and `ath10k_dbg_dump()` implement mask-gated debug logging and hex dumps with tracepoint emission.

## Control Flow

Basic logging functions format variadic messages through `va_format`, emit device log messages, and fire tracepoints. Hardware/firmware/board/boot print helpers read current `struct ath10k` state and firmware buffers to emit diagnostic summaries during probe and on request.

Firmware stats collection starts when users open `fw_stats` or when ethtool stats are requested. `ath10k_debug_fw_stats_request()` resets prior lists, sends WMI stats requests until `fw_stats_done` becomes true, and waits on `fw_stats_complete`. `ath10k_debug_fw_stats_process()` is called from WMI event handling, pulls stats from the skb, identifies start/end of multi-event stats streams using pdev-list presence, splices valid pdev/vdev/peer lists into persistent debug storage, updates station RX duration when peer stats are enabled, enforces peer/vdev count limits, and completes waiters.

Debugfs write paths generally parse user input, take `conf_mutex`, validate device state, update cached debug state, and optionally send WMI/HTT/HIF commands if firmware is running. Examples include firmware dbglog configuration, register writes, diagnostic memory writes, packet logging enable/disable, noise-floor calibration period, ANI enable, BT coexistence, peer stats restart, warm reset, and PS state reporting.

`ath10k_debug_start()` runs during firmware start. It starts HTT stats polling if enabled, applies firmware dbglog configuration, enables or disables pktlog, and applies cached noise-floor calibration period for BMI firmware. `ath10k_debug_stop()` fetches calibration data before firmware shutdown when possible, cancels non-sync HTT delayed work, and disables pktlog. `ath10k_debug_register()` creates the debugfs directory and files after firmware service bits are known; `ath10k_debug_unregister()` cancels delayed HTT work synchronously.

Crash simulation accepts `soft`, `hard`, `assert`, and `hw-restart` keywords. These either send firmware hang/assert-triggering WMI commands or queue core recovery. Register and memory access files expose direct HIF register and diagnostic window operations guarded by state checks.

## Dependencies

The file depends on `core.h` for the device object and shared stats structures, `debug.h` for declarations and masks, `hif.h` for register/diagnostic access, and `wmi-ops.h` for firmware commands and stats parsing/filling. Kernel dependencies include debugfs, vmalloc, firmware CRC32, kstrtox parsing, copy-to/from-user helpers, ethtool stats interfaces, workqueues, completions, locks, and tracepoints declared through `trace.h`.

## Integration Points

- `core.c` calls debug creation/destruction during device allocation, debug registration after mac/coredump setup, debug start/stop during firmware lifecycle, and debug print helpers during probe.
- WMI event handling calls `ath10k_debug_fw_stats_process()`, `ath10k_debug_tpc_stats_process()`, and `ath10k_debug_tpc_stats_final_process()` to deliver asynchronous firmware responses.
- mac80211 ethtool hooks use `ath10k_debug_get_et_strings()`, `ath10k_debug_get_et_sset_count()`, and `ath10k_debug_get_et_stats()`.
- Firmware recovery is integrated through debugfs crash simulation and BT/peer-stats settings that may queue `ath10k_core_start_recovery()`.
- DFS integration reads `ar->dfs_detector` stats and can call `ieee80211_radar_detected()` from debugfs when certified DFS support is enabled.
- Thermal, packet log, coexistence, station TID stats, and PS state debugfs files bridge user input into WMI/mac80211 state.

## Risks

- Several debugfs files can alter live firmware state or write target memory/registers. Permission bits limit access, but incorrect writes can crash firmware or hardware.
- Many operations depend on `ar->state` and `conf_mutex`; adding new debugfs operations without consistent locking can race start/stop/recovery.
- Firmware stats are assembled from asynchronous multi-event streams without an explicit end marker. The pdev-list start/end heuristic is subtle and can drop or misclassify malformed events.
- Buffer sizes are fixed for stats and TPC text output. The code uses `scnprintf`, but new fields can silently truncate output.
- Some debugfs entries are conditional on firmware service bits. Moving registration earlier than service discovery would expose unsupported controls.
- `ath10k_tpc_stats_final_open()` requests final TPC stats but fills output from `ar->debug.tpc_stats`, while final-process stores `tpc_stats_final`; this is a suspicious integration point to verify before changing related code.
- `debug_unregister()` cancels delayed work but does not remove the debugfs tree directly in the shown code; lifecycle ordering with mac80211/wiphy debugfs cleanup matters.

## Test and Build Signals

- Build with `CONFIG_ATH10K_DEBUGFS`, `CONFIG_ATH10K_DEBUG`, `CONFIG_MAC80211_DEBUGFS`, and `CONFIG_ATH10K_DFS_CERTIFIED` both enabled and disabled to cover real implementations and stubs.
- Runtime debugfs smoke tests should read all read-only files, validate permission-sensitive write files reject malformed input, and verify state-dependent files return `-ENETDOWN` when firmware is stopped.
- Firmware stats tests should exercise multi-event stats streams, peer stats enabled/disabled behavior, timeout handling, vdev/peer count limits, and ethtool fallback to zero stats.
- Crash-simulation tests should verify `soft`, `hard`, `assert`, and `hw-restart` paths either send expected WMI commands or queue recovery.
- Register/memory debugfs tests should validate alignment checks, target state checks, copy-to/from-user error handling, and no leaks on vmalloc failure.
- TPC, pktlog, BT coexistence, peer stats, warm reset, and PS state tests should confirm WMI command failures are surfaced without corrupting cached driver state.
