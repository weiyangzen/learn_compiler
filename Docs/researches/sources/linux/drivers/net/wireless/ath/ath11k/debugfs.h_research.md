# Research: sources/linux/drivers/net/wireless/ath/ath11k/debugfs.h

## Purpose

`debugfs.h` is the public debugfs contract for the ath11k driver. It defines debugfs-related constants, statistics type selectors, packet log metadata, firmware debug-log controls, direct buffer ring debug structures, exported debugfs lifecycle APIs, helper predicates used by datapath code, and no-op fallbacks for builds without `CONFIG_ATH11K_DEBUGFS`.

## Important APIs and Data Structures

- `enum ath11k_dbg_htt_ext_stats_type` assigns userspace-visible HTT extended stats request types. Values include reset, PDEV TX/RX, hardware queues, scheduler, TQM, peer info, ring/SRNG/SFM info, CCA, TWT, REO resource stats, backpressure, TXBF, PHY counters/stats, and peer control-path TX/RX stats.
- `ATH11K_DEBUG_DBR_ENTRIES_MAX` fixes the DBR circular history size at 512 entries.
- `enum ath11k_dbg_dbr_event`, `struct ath11k_dbg_dbr_entry`, `struct ath11k_dbg_dbr_data`, and `struct ath11k_debug_dbr` describe direct buffer ring debug storage and synchronization.
- `struct debug_htt_stats_req` is the state object used by `debugfs_htt_stats.c` for one in-flight HTT stats dump. It carries request completion state, PDEV/type, optional peer MAC address, completion object, output length, and a flexible output buffer.
- `struct ath_pktlog_hdr`, `enum ath11k_pktlog_filter`, `enum ath11k_pktlog_mode`, and `enum ath11k_pktlog_enum` define pktlog filtering, mode selection, and packet log record shape.
- `enum ath11k_dbg_aggr_mode` defines aggregation mode selectors used by debug code outside this header's immediate file set.
- `enum fw_dbglog_wlan_module_id`, `enum fw_dbglog_log_level`, and `struct ath11k_fw_dbglog` describe firmware debug-log module identifiers, log levels, and value packing for WMI debug log configuration.
- Exported APIs under `CONFIG_ATH11K_DEBUGFS` include `ath11k_debugfs_soc_create()`, `ath11k_debugfs_soc_destroy()`, `ath11k_debugfs_pdev_create()`, `ath11k_debugfs_pdev_destroy()`, `ath11k_debugfs_register()`, `ath11k_debugfs_unregister()`, `ath11k_debugfs_fw_stats_process()`, `ath11k_debugfs_fw_stats_init()`, `ath11k_debugfs_op_vif_add()`, and `ath11k_debugfs_add_dbring_entry()`.
- Inline helper predicates expose debug flags to datapath code: packet log lite mode, packet log RX stats mode, packet log peer matching, extended TX/RX stats enablement, and active RX filter.

## Control Flow

The header is split by `CONFIG_ATH11K_DEBUGFS`. When enabled, it declares real functions implemented in `debugfs.c` and exposes inline helpers that read `ar->debug` state. When disabled, lifecycle and processing functions become empty or return success, feature predicates return false or zero, and DBR entry recording is compiled away. This keeps callers simple: core, datapath, mac80211, and WMI code can invoke debugfs hooks unconditionally while the build flag controls behavior.

HTT stats control starts with a debugfs user selecting an `ath11k_dbg_htt_ext_stats_type`, then `debugfs_htt_stats.c` stores that type in `struct debug_htt_stats_req`. For peer-related stats, the same request object can carry a peer MAC address. Firmware responses append formatted output into the flexible `buf[]` while `cmpln` signals completion.

Packet logging control uses the enum and inline helpers to coordinate between debugfs configuration and RX/TX datapath decisions. Debugfs write handlers set `ar->debug.pktlog_filter`, `ar->debug.pktlog_mode`, and optional peer state; datapath code can then call the inline helpers without knowing debugfs internals.

## Dependencies

The header includes `hal_tx.h` and assumes ath11k core types such as `struct ath11k`, `struct ath11k_base`, `struct ath11k_fw_stats`, `struct ieee80211_hw`, `struct ieee80211_vif`, `struct hal_srng`, `enum wmi_direct_buffer_module`, and `enum wmi_debug_log_param` are available through surrounding driver includes.

It depends on standard kernel types and facilities such as `u8/u16/u32/u64`, `bool`, `BIT()`, `ETH_ALEN`, `struct completion`, `struct dentry`, `spinlock_t`, flexible arrays, and Ethernet address comparison.

## Integration Points

- `debugfs.c` implements the lifecycle functions, firmware stats processing, packet log controls, DBR recording, and VIF TWT debugfs creation declared here.
- `debugfs_htt_stats.c` consumes `enum ath11k_dbg_htt_ext_stats_type`, `ATH11K_HTT_STATS_BUF_SIZE`, and `struct debug_htt_stats_req` for HTT stats requests.
- Datapath RX/TX and packet logging code can use the inline helpers to check whether debug features are active and whether a peer matches the configured pktlog peer address.
- WMI event handling can call `ath11k_debugfs_fw_stats_process()` after firmware stats responses and can use `ath11k_fw_dbglog` packing for firmware debug log configuration.
- Direct buffer ring producers can call `ath11k_debugfs_add_dbring_entry()` without embedding debugfs allocation or locking details.

## Risks

- The numeric values in `enum ath11k_dbg_htt_ext_stats_type`, firmware module IDs, packet log types, and filter bits are ABI-like within the driver/debugfs workflow. Changing them can break scripts or mismatch firmware expectations.
- The disabled-debugfs stubs intentionally hide all debug behavior. Callers must not depend on side effects from debugfs hooks when `CONFIG_ATH11K_DEBUGFS` is off.
- Inline helpers read `ar->debug` fields without locking. They are suitable for lightweight datapath predicates but can observe concurrent debugfs updates.
- `struct debug_htt_stats_req` embeds a flexible array and must be allocated with enough trailing space. Under-allocation would corrupt memory during HTT stats formatting.
- Firmware debug-log module identifiers are long and firmware-facing; adding/removing IDs requires matching target firmware definitions.

## Test and Build Signals

- Build signal with debugfs enabled: declarations must match the definitions in `debugfs.c` and `debugfs_htt_stats.c`, including signatures for DBR and stats hooks.
- Build signal with debugfs disabled: call sites across ath11k should still compile and link through the no-op inline functions.
- Static checks should confirm no enum values exceed storage assumptions such as `u8 type` in `struct debug_htt_stats_req`.
- Runtime signal: debugfs writes to HTT stats type, packet logging, and DBR controls should update fields queried by the inline helper predicates.
- Compatibility signal: userspace scripts that echo HTT stats type numbers or pktlog filter bits rely on the values in this header remaining stable.
