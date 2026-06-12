# Research: sources/linux/drivers/net/wireless/ath/ath12k/debugfs.c

## Purpose

`debugfs.c` implements ath12k debugfs files for firmware crash simulation, DFS radar simulation, TPC statistics, extended RX statistics, per-vif link statistics, device DP statistics, firmware vdev/beacon/pdev statistics, and debugfs directory/symlink registration.

## Important APIs and Data Structures

Public entry points are `ath12k_debugfs_soc_create()`, `ath12k_debugfs_soc_destroy()`, `ath12k_debugfs_pdev_create()`, `ath12k_debugfs_register()`, `ath12k_debugfs_unregister()`, and `ath12k_debugfs_op_vif_add()`. Important file operations include `fops_simulate_radar`, `fops_simulate_fw_crash`, `fops_tpc_stats`, `fops_tpc_stats_type`, `fops_extd_rx_stats`, `ath12k_fops_link_stats`, `fops_device_dp_stats`, and firmware stats fops.

The file uses `struct ath12k_debug`, `struct wmi_tpc_stats_arg`, `struct ath12k_link_stats`, `struct ath12k_device_dp_stats`, firmware stats request parameters, and many rate/TPC constants from `debugfs.h` and WMI headers.

## Control Flow

SoC creation creates or reuses the root `ath12k` debugfs directory and creates a bus/device-specific directory. Pdev creation adds SoC-level files for firmware crash simulation and device DP stats. Per-radio registration creates `macN`, optional symlinks under mac80211 debugfs, optional DFS radar simulation for 5 GHz radios, TPC stats controls, HTT stats, firmware stats, and extended RX stats. Unregistration removes symlinks and the per-radio tree.

Crash simulation accepts only `assert` and sends a WMI force-firmware-hang command through the first available radio. Radar simulation calls `ath12k_wmi_simulate_radar()` under the wiphy lock. TPC stats read opens allocate a large buffer, request firmware stats, wait for completion, format per-rate TPC tables, free WMI-owned stats memory, and serve the buffer until release. Extended RX stats toggles monitor-status RX TLV filters on RXDMA monitor destination rings. Link stats snapshots per-link counters for a vif. Device DP stats formats accumulated RX/TX error and ring counters. Firmware stats files request WMI stats, dump them to a buffer, reset cached stats, and serve them through read.

## Dependencies

The implementation depends on debugfs, mac80211 wiphy locks/debugfs dirs, WMI commands and stats events, DP TX RX-filter setup, DP device statistics, HTT debugfs stats registration, firmware stats dump/reset helpers, RCU, spinlocks, completions, and ath12k logging. It is compiled only when `CONFIG_ATH12K_DEBUGFS` enables the prototypes in `debugfs.h`.

## Integration Points

Core SoC and pdev creation call the SoC/pdev debugfs helpers. MAC registration calls per-radio debugfs registration and per-vif `ath12k_debugfs_op_vif_add()`. WMI event handlers must complete TPC requests and populate `ar->debug.tpc_stats`. DP updates device and link stats consumed here. Userspace interacts through debugfs files to trigger diagnostics and retrieve stats.

## Risks

Several files actively change firmware or datapath state, especially firmware crash simulation, radar simulation, TPC requests, and extended RX stats filters. TPC formatting uses fixed-size buffers and complex index calculations over firmware-provided arrays; bad firmware data can lead to truncated output or invalid indexing if upstream validation is missing. Some allocations use `GFP_ATOMIC` in debugfs open paths even though the call context may allow sleeping. Link stats rely on `links_map` and RCU-protected link pointers under wiphy lock. Device DP stats use a fixed 4096-byte buffer for many counters, so output may truncate silently through `scnprintf()`.

## Test and Build Signals

Build with `CONFIG_ATH12K_DEBUGFS` and without it to validate real and stub paths. Runtime validation should check debugfs tree creation/removal, symlink targets, crash simulation, radar simulation on DFS-capable radios, TPC stats timeout and success paths, RX filter toggling, link stats for multi-link vifs, device DP stats formatting, and firmware stats reads. Recovery tests should ensure debugfs files do not dereference stale radio/base state during restart or unregister.
