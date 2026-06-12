# Research: sources/linux/drivers/net/wireless/ti/wl1251/debugfs.c

## Purpose
This file creates WL1251 debugfs files for firmware statistics, software retry counters, TX queue length/status, and debugfs lifecycle management.

## Important APIs/Data Structures
- `DEBUGFS_READONLY_FILE()` creates simple read-only files for scalar driver fields.
- `DEBUGFS_FWSTATS_FILE()` creates read handlers that refresh firmware stats and print one nested `wl->stats.fw_stats` field.
- `wl1251_debugfs_update_stats()` wakes the device from ELP, refreshes firmware statistics at most once per second while ON, and returns it to ELP.
- `wl1251_debugfs_add_files()` and `wl1251_debugfs_delete_files()` create/remove all stat files.
- `wl1251_debugfs_reset()`, `wl1251_debugfs_init()`, and `wl1251_debugfs_exit()` manage counters, allocation, root directory, and cleanup.

## Control Flow
Initialization allocates `wl->stats.fw_stats`, creates a root directory named by `KBUILD_MODNAME`, creates `fw-statistics`, initializes the timestamp, and adds all files. Reads of firmware-stat files call `wl1251_debugfs_update_stats()`, which locks `wl->mutex`, wakes the chip, conditionally calls `wl1251_acx_statistics()`, updates the timestamp, sleeps ELP, unlocks, and formats the requested field. Exit removes every file, frees stats memory, and removes directories.

## Dependencies
This file depends on Linux debugfs/simple_read helpers, skb queue length, allocation, `wl1251.h`, ACX statistics layout and query helper, and power-save ELP helpers.

## Integration Points
- Exposes `struct acx_statistics` fields declared in `acx.h`.
- Uses `wl1251_acx_statistics()` implemented in `acx.c`.
- Reads driver TX queue state from `wl->tx_queue` and `wl->tx_queue_stopped`.
- Managed by WL1251 core init/exit paths.

## Risks
- `debugfs_create_*()` return values are not checked for errors or `ERR_PTR`, so partial creation may only surface later during removal or reads.
- Stats reads perform device wakeups and firmware commands under `wl->mutex`; debugfs access can perturb power state and block on firmware.
- If `wl1251_acx_statistics()` fails, stale stats may still be printed because the read handler ignores the return value.
- File add/delete lists are long and manually mirrored, so additions can leak files if delete is not updated.

## Test/Build Signals
- Build requires `CONFIG_DEBUG_FS` support through kernel debugfs APIs and ACX statistics fields.
- Runtime tests should mount debugfs, verify root and `fw-statistics` entries, read all files while device is ON/OFF/ELP, and ensure exit removes entries without leaks.
- Useful signals are firmware stats refresh cadence, retry counters reset, and TX queue status showing `s` or `r`.
