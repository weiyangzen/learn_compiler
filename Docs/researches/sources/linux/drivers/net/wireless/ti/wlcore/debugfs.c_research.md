# Research: sources/linux/drivers/net/wireless/ti/wlcore/debugfs.c

## Purpose
`debugfs.c` creates wlcore debugfs files for observing driver/firmware state and changing selected runtime settings. It exposes counters, driver and VIF state dumps, power/recovery controls, power-save and scan tunables, RX streaming controls, firmware statistics, raw device memory access, sleep authorization, and firmware logger routing.

## Important APIs and Data Structures
- `wl1271_format_buffer()` formats small debugfs reads into user buffers.
- `wl1271_debugfs_update_stats()` refreshes firmware stats at most once per `WL1271_DEBUGFS_STATS_LIFETIME` while the device is on.
- Macro-generated files come from `DEBUGFS_READONLY_FILE`, `WL12XX_CONF_DEBUGFS`, and `DEBUGFS_ADD` helpers.
- Writable controls include `gpio_power`, `start_recovery`, `dynamic_ps_timeout`, `forced_ps`, `split_scan_timeout`, `dtim_interval`, `suspend_dtim_interval`, `beacon_interval`, `rx_streaming/interval`, `rx_streaming/always`, `beacon_filtering`, `sleep_auth`, `fw_logger`, and `dev/mem`.
- State dump readers include `driver_state_read()`, `vifs_state_read()`, `fw_stats_raw_read()`, and `tx_queue_len_read()`.
- Lifecycle APIs are `wl1271_debugfs_init()`, `wl1271_debugfs_exit()`, `wl1271_debugfs_reset()`, and `wl1271_debugfs_update_stats()`.

## Control Flow
Initialization creates a root directory under the wiphy debugfs directory, allocates `wl->stats.fw_stats`, registers core files, then delegates chip-specific debugfs creation through `wlcore_debugfs_init()`. Read handlers format values or refresh firmware stats before copying to user space. Write handlers parse user input, validate ranges, lock `wl->mutex`, optionally resume runtime PM, update `wl->conf` or hardware state, issue ACX/command changes, then release PM and the mutex.

Raw device memory reads/writes validate 4-byte alignment, cap transfers to `4 * PAGE_SIZE`, switch the wlcore partition to the requested address window, perform raw IO, restore the old partition, and update file offsets on success.

## Dependencies
This file depends on debugfs/VFS helpers, runtime PM, skb/slab APIs, `wlcore.h`, `debug.h`, `acx.h`, `ps.h`, `io.h`, `tx.h`, and `hw_ops.h`. It calls ACX helpers, command firmware logger config, power helpers from `io.h`, TX queue helpers, and chip-specific debugfs hooks.

## Integration Points
It is initialized from wlcore device setup and uses `wl->hw->wiphy->debugfsdir`. It reads and mutates `wl->conf`, `wl->stats`, `wl->flags`, VIF state, firmware stats buffers, and partitions shared with the rest of wlcore. Debugfs settings affect later ACX initialization or immediately reconfigure active firmware where the handler resumes the device and sends commands.

## Risks
Debugfs write handlers can alter live power, PS, RX streaming, firmware logging, and device memory; misuse can destabilize the device. `dev/mem` intentionally bypasses normal translated accesses after manually changing partitions, so restore failures leave the device in a bad IO mapping. Several state dumps use fixed buffer sizes, so excessive VIF/state growth risks truncation. Firmware stats refresh assumes `wl->stats.fw_stats` matches the chip-specific stats layout and length.

## Test and Build Signals
Build coverage requires `CONFIG_DEBUG_FS` paths and chip-specific debugfs hooks to compile. Runtime signals include the `wlcore` debugfs directory appearing, readable counters/state files, writable range validation returning `-ERANGE`/`-EINVAL` for bad input, firmware stats refreshing while the device is on, successful runtime PM balance, and clean allocation/free of `wl->stats.fw_stats`.
