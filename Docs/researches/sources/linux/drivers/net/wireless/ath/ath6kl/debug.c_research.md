# Research: sources/linux/drivers/net/wireless/ath/ath6kl/debug.c

## Purpose

`debug.c` implements ath6kl logging, target statistics reads, optional debug tracing helpers, firmware log buffering, debugfs files, diagnostic register access, roaming controls, QoS test controls, and power-management tuning hooks. A small always-built surface provides `ath6kl_info()`, `ath6kl_warn()`, `ath6kl_err()`, and `ath6kl_read_tgt_stats()`, while most operational debug functionality is compiled under `CONFIG_ATH6KL_DEBUG`.

## Important APIs and Data Structures

Public logging APIs are `ath6kl_printk()`, `ath6kl_info()`, `ath6kl_err()`, `ath6kl_warn()`, and, in debug builds, `ath6kl_dbg()` and `ath6kl_dbg_dump()`. `struct ath6kl_fwlog_slot` wraps firmware log records with a timestamp, length, and fixed-size payload. `diag_reg[]` defines legal diagnostic register ranges for debugfs register dumps and writes. Debugfs file operations expose target stats, credit distribution stats, endpoint stats, firmware logs, firmware log mask, diagnostic register selection/dump/write, workaround stats, roam table, forced roam, roam mode, keepalive, disconnect timeout, QoS stream creation/deletion, background scan interval, listen interval, and power parameters.

## Control Flow

Statistics reads acquire `ar->sem`, set a pending bit, issue a WMI command, wait on `ar->event_wq`, and clear through event-side updates. Firmware log events allocate an skb record, append it to `ar->debug.fwlog_queue`, complete a blocking reader, and trim the queue to `ATH6KL_FWLOG_MAX_ENTRIES`. Debugfs reads format driver or firmware state into temporary kernel buffers and use `simple_read_from_buffer()` or `copy_to_user()`. Debugfs writes parse user input, validate ranges, update cached debug fields, and often issue WMI commands immediately.

Roam table reads issue `ath6kl_wmi_get_roam_tbl_cmd()`, wait for `ath6kl_debug_roam_tbl_event()` to cache the WMI event, and then render the table. Register dumps either read one selected diagnostic register or iterate all known ranges through `ath6kl_diag_read32()`. Initialization is split between `ath6kl_debug_init()` for early firmware-log queue setup and `ath6kl_debug_init_fs()` for debugfs files after cfg80211/debugfs is available.

## Dependencies

The file depends on `core.h`, `debug.h`, `target.h`, local WMI commands, target diagnostic helpers, kernel debugfs/file APIs, skbuff queues, vmalloc/kzalloc, user-copy helpers, tracepoints, and endian conversion helpers. Several debugfs controls assume a valid first VIF from `ath6kl_vif_first()` and an initialized WMI context.

## Integration Points

HIF/HTC code calls `ath6kl_dump_registers()`, `dump_cred_dist_stats()`, and logging helpers during interrupt and credit processing. Firmware/WMI event paths call `ath6kl_debug_fwlog_event()`, `ath6kl_debug_roam_tbl_event()`, `ath6kl_debug_set_keepalive()`, and `ath6kl_debug_set_disconnect_timeout()`. Userspace integrates through debugfs under the per-wiphy debugfs directory.

## Risks

Many debugfs write handlers are direct control surfaces into firmware behavior and diagnostic memory, so validation matters. Register write parsing uses an `addr=value` text format and must reject out-of-range or unaligned addresses. Blocking firmware-log reads coordinate with completions and queue locks; cleanup completes waiters and purges the queue, but races around `fwlog_open` are only guarded by a boolean. Several handlers assume `ath6kl_vif_first()` succeeds and return `-EIO` otherwise. Buffer sizing is mostly fixed or estimated with truncation guards, so format expansion can silently truncate output if not maintained.

## Test and Build Signals

Build with and without `CONFIG_ATH6KL_DEBUG` should both succeed because `debug.h` supplies stubs for debug-only APIs. Runtime signals include usable debugfs entries, successful target stats waits, firmware log read/blocking-read behavior, endpoint and credit stats rendering, valid diagnostic register dumps, and WMI command success for roam/keepalive/QoS/power controls. Useful tests include malformed debugfs writes, no-VIF reads, firmware-log overflow trimming, interrupted waits, and register read/write rejection for invalid addresses.
