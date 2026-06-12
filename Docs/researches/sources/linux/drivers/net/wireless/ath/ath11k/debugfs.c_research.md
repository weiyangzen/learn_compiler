# Research: sources/linux/drivers/net/wireless/ath/ath11k/debugfs.c

## Purpose

`debugfs.c` implements the ath11k driver's debugfs-facing control and inspection surface. It creates SoC, PDEV, and VIF debugfs files for firmware statistics, HTT statistics bootstrap, packet logging, firmware debug log configuration, simulated failure paths, RX/TX extended statistics toggles, direct buffer ring diagnostics, power-save state accounting, optional SRAM dumps, and TWT dialog test commands. The file is compiled only when `CONFIG_ATH11K_DEBUGFS` is enabled and is paired with inline no-op stubs in `debugfs.h` when debugfs is disabled.

## Important APIs and Data Structures

- `ath11k_debugfs_soc_create()` and `ath11k_debugfs_soc_destroy()` manage the top-level `/sys/kernel/debug/ath11k/<bus-dev>` directory.
- `ath11k_debugfs_pdev_create()` and `ath11k_debugfs_pdev_destroy()` add SoC-level files such as `simulate_fw_crash`, `soc_dp_stats`, and optional `sram`.
- `ath11k_debugfs_register()` creates per-PDEV `macN` directories, a phy debugfs symlink, HTT and firmware stats files, pktlog controls, DFS controls, DBR controls, and power-save controls.
- `ath11k_debugfs_unregister()` tears down DBR debug objects owned through `ar->debug.dbr_debug[]`; the parent directory removal is handled elsewhere through recursive debugfs removal.
- Firmware statistics file operations are grouped as `fops_pdev_stats`, `fops_vdev_stats`, and `fops_bcn_stats`. They allocate `ATH11K_FW_STATS_BUF_SIZE`, request WMI stats, format results with `ath11k_wmi_fw_stats_fill()`, and return data through `simple_read_from_buffer()`.
- Control file operations include `fops_simulate_fw_crash`, `fops_extd_tx_stats`, `fops_extd_rx_stats`, `fops_pktlog_filter`, `fops_fw_dbglog`, `fops_dbr_debug`, `fops_ps_state_enable`, `fops_ps_timekeeper_enable`, and TWT-specific file operations.
- DBR diagnostics use `struct ath11k_debug_dbr`, `struct ath11k_dbg_dbr_data`, and `struct ath11k_dbg_dbr_entry` from `debugfs.h`. `ath11k_debugfs_add_dbring_entry()` records ring head/tail pointers, jiffies timestamp, and event type in a lock-protected circular buffer.
- Packet logging uses `enum ath11k_pktlog_filter` and `enum ath11k_pktlog_mode` from the header, then programs WMI pktlog and HTT RX monitor filters.

## Control Flow

Initialization starts with `ath11k_debugfs_soc_create()`, which locates or creates the global `ath11k` debugfs root, then creates a bus/device-specific directory. `ath11k_debugfs_pdev_create()` adds SoC-wide files if the device is not already registered. `ath11k_debugfs_register()` creates a per-radio `macN` directory, adds a symlink under the associated wiphy debugfs directory, calls `ath11k_debugfs_htt_stats_init()` and `ath11k_debugfs_fw_stats_init()`, and conditionally exposes DFS, DBR, and peer power-save controls according to band, hardware, and WMI service capabilities.

Read-style statistics files perform work in their `.open` handlers. PDEV and VDEV stats lock `ar->conf_mutex`, require `ATH11K_STATE_ON`, allocate a vmalloc buffer, send `ath11k_mac_fw_stats_request()`, format the accumulated `ar->fw_stats`, and store the buffer in `file->private_data`. Beacon stats iterate active VDEVs, request one beacon stats response per active VDEV, and rely on `ath11k_debugfs_fw_stats_process()` to splice received beacon stats into `ar->fw_stats.bcn` and complete the request after all started VDEVs are represented.

Write-style controls parse user input, validate radio state where needed, then issue WMI or HTT commands. Examples include `simulate_fw_crash` sending a firmware hang command or queuing reset work, `ext_rx_stats` programming monitor status RX TLV filters across RXDMA rings, `pktlog_filter` enabling/disabling WMI pktlog plus HTT PPDU stats and monitor filters, `fw_dbglog_config` batching module bitmap words before applying firmware debug logging, and TWT files sending add/delete/pause/resume WMI dialog commands from per-VIF debugfs directories.

DBR debug control is lazy. Writing `enable_dbr_debug` with an enabled module allocates a debug object, creates a module subdirectory (`spectral` or `CFR`), initializes a 512-entry circular buffer, and exposes `dump_dbr_debug`. Runtime producers call `ath11k_debugfs_add_dbring_entry()` to append entries under a spinlock; readers dump the ring into a temporary text buffer.

## Dependencies

This file depends on Linux debugfs, file operation helpers, vmalloc/kzalloc memory management, spinlocks, mutexes, completions, WMI command helpers, DP/HTT TX filter helpers, HAL ring state, mac80211 station/VIF iteration, HIF memory reads, and driver-local structures from `core.h`, `debug.h`, `wmi.h`, `hal_rx.h`, `dp_tx.h`, `debugfs_htt_stats.h`, `peer.h`, and `hif.h`.

It depends heavily on fields owned outside this file: `ar->debug`, `ar->fw_stats`, `ar->conf_mutex`, `ar->data_lock`, `ar->state`, `ar->arvifs`, `ar->dp.rx_mon_status_refill_ring`, `ab->debugfs_soc`, `ab->soc_stats`, `ab->hw_params`, `ab->wmi_ab.svc_map`, and per-VIF debugfs directories from mac80211.

## Integration Points

- WMI integration: firmware stats requests, pktlog enable/disable, forced firmware hang, firmware debug log configuration, radar simulation, peer power-save pdev parameter changes, and TWT dialog commands.
- DP/HTT integration: monitor RX filter programming, PPDU stats tag requests for pktlog, and HTT stats initialization delegated to `debugfs_htt_stats.c`.
- Firmware stats integration: `ath11k_debugfs_fw_stats_process()` is called from WMI stats event handling to handle beacon stats completion.
- mac80211 integration: symlink creation under `wiphy->debugfsdir`, station iteration for power-save counters, and VIF debugfs TWT controls in `ath11k_debugfs_op_vif_add()`.
- Hardware/bus integration: `ath11k_hif_read()` backs SRAM dump reads when the hardware parameters advertise an SRAM dump range.

## Risks

- Many debugfs writes can materially change firmware behavior. `simulate_fw_crash`, pktlog, RX filters, debug logging, TWT commands, and peer power-save toggles are intended for diagnostics and can disrupt live traffic.
- Several paths require `ATH11K_STATE_ON`; callers receive `-ENETDOWN` when debugfs is used before the radio is active or during teardown.
- Firmware stats and HTT/RX filter commands are synchronous from the debugfs caller's perspective and can fail due to firmware timeout, invalid state, or memory allocation failure.
- DBR debug initialization has partial-allocation error paths. If directory creation succeeds but entry allocation fails, callers receive an error and later unregister cleanup must handle any partially initialized state.
- `ath11k_debug_dump_dbr_entries()` indexes `event_id_to_string` by stored event values; producers currently validate event values, but corrupted entries could produce invalid indexing.
- `ath11k_debugfs_pdev_destroy()` and `ath11k_debugfs_soc_destroy()` both recursively remove `ab->debugfs_soc`; ownership sequencing outside this file must avoid double-use after removal.

## Test and Build Signals

- Build signal: compile with `CONFIG_ATH11K_DEBUGFS=y` to include this file; compile with it disabled to exercise header stubs instead.
- Runtime smoke tests: verify expected debugfs directories under `/sys/kernel/debug/ath11k/<bus-dev>/macN`, the wiphy symlink, and conditional files for DFS, DBR, SRAM, and peer power-save service support.
- Firmware stats signals: reading `fw_stats/pdev_stats`, `fw_stats/vdev_stats`, and `fw_stats/beacon_stats` should return formatted text or clear errors such as `-ENETDOWN`, `-ENOMEM`, or firmware request failures.
- Control signals: writes to `ext_tx_stats`, `ext_rx_stats`, `pktlog_filter`, `fw_dbglog_config`, and `ps_state_enable` should update the matching readback files and emit warnings on command failures.
- DBR signals: enabling DBR debug should create module subdirectories and `dump_dbr_debug`; recorded ring entries should show head pointer, tail pointer, timestamp, and event strings.
- TWT signals: eligible AP VIFs and STA VIFs with `WMI_TLV_SERVICE_STA_TWT` should gain `twt/add_dialog`, `del_dialog`, `pause_dialog`, and `resume_dialog` files.
