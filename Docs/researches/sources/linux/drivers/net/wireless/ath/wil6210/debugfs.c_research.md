# Research: sources/linux/drivers/net/wireless/ath/wil6210/debugfs.c

## Purpose

`debugfs.c` exposes the wil6210 driver's internal state and selected control hooks through debugfs. It is the main diagnostics surface for rings, status rings, mailbox state, firmware capabilities, station/TID state, beamforming, temperature, link statistics, suspend statistics, PMC buffers, raw WMI injection, management frame transmit, recovery control, LED controls, and selected register or memory reads.

## Important APIs and Data Structures

- `wil6210_debugfs_init()` creates the driver's debugfs directory below the wiphy debugfs directory and registers all files, register offsets, ISR views, blobs, and PMC state.
- `wil6210_debugfs_remove()` tears down the debugfs tree, frees debugfs backing data, and releases PMC allocations.
- `struct dbg_off` and `enum dbg_off_type` describe debugfs scalar entries backed by driver fields, static globals, or IO memory.
- File operation tables such as `fops_rxon`, `fops_rbufcap`, `fops_back`, `fops_pmccfg`, `fops_pmcdata`, `fops_wmi`, `fops_tx_latency`, `fops_link_stats`, `fops_led_cfg`, `fops_suspend_stats`, and `fops_compressed_rx_status` bind debugfs nodes to read/write handlers.
- Show helpers including `ring_show()`, `srings_show()`, `mbox_show()`, `memread_show()`, `txdesc_show()`, `status_msg_show()`, `rx_buff_mgmt_show()`, `bf_show()`, `temp_show()`, `link_show()`, `info_show()`, `sta_show()`, `mids_show()`, `fw_capabilities_show()`, and `fw_version_show()` format internal state through `seq_file`.
- Global selectors `mem_addr`, `dbg_txdesc_index`, `dbg_ring_index`, `dbg_status_msg_index`, and `dbg_sring_index` choose which object later debugfs reads inspect.

## Control Flow

Initialization allocates `wil->dbg_data.data_arr`, initializes PMC, creates fixed files from `dbg_files`, creates ISR and pseudo-ISR register views, registers IO blobs, and registers offset-backed scalar entries for `wil6210_priv`, CSR registers, and static debug selectors. Read-side control is mostly `single_open()` or `DEFINE_SHOW_ATTRIBUTE()` into a formatter that snapshots ring descriptors, mailbox entries, station structures, or statistics. Write-side control parses user input with `kstrto*()`/`sscanf()`/bounded copies, then invokes driver operations such as `wmi_rxon()`, `wil_rx_refill()`, `wil_pmc_alloc()`, `wil_pmc_free()`, `wil_cfg80211_mgmt_tx()`, `wmi_send()`, `wil_set_recovery_state()`, `wmi_get_link_statistics()`, LED WMI commands, and EDMA configuration changes.

## Dependencies

The file depends on Linux debugfs, seq_file, file operations, user-copy helpers, and kernel networking structures. It relies heavily on `wil6210_priv`, `wil6210_vif`, `wil_ring`, `wil_status_ring`, `wil_sta_info`, WMI command helpers, tx/rx descriptor helpers, PMC APIs from `pmc.h`, and low-level register access helpers from the wil6210 core.

## Integration Points

`pcie_bus.c` calls `wil6210_debugfs_init()` during probe after the netdev/wiphy setup and calls `wil6210_debugfs_remove()` during remove. `pmc.c` provides the binary/readable PMC files exposed here. `main.c` recovery and reset state is surfaced through the recovery file. `netdev.c`, TX/RX code, WMI code, and station aggregation state are inspected through the ring, status, and station report files.

## Risks

Many entries expose live hardware and driver state without a stable userspace ABI, so invalid selectors or concurrent reset can produce partial snapshots. Write handlers can trigger firmware commands, recovery transitions, WMI injection, or EDMA settings; they must preserve bounds checks and active-interface guards. Raw IO memory and blob reads depend on `wil_mem_access_lock()` and address translation staying correct, otherwise debug reads could touch invalid device windows. Large seq output can race with station or ring teardown unless locking and state checks remain aligned with the core driver.

## Test and Build Signals

Build coverage requires `CONFIG_DEBUG_FS`-compatible kernel APIs, `DEFINE_SHOW_ATTRIBUTE`, and all referenced wil6210 helpers. Runtime signals include successful probe creating `/sys/kernel/debug/ieee80211/.../wil6210`, readable ring/status/fw files, safe failures for malformed writes, no warnings during reset while debugfs is open, and successful cleanup on PCI remove.
