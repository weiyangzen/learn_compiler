# Research: sources/linux/drivers/crypto/intel/iaa/iaa_crypto_stats.c

## Purpose
This file implements the optional debug and accounting layer for the Intel IAA crypto path. It tracks global compression/decompression counters, per-device counters, and per-workqueue counters, then exposes them through `debugfs` under `iaa_crypto/`.

## Important APIs/Data Structures
- Global `atomic64_t` counters record call counts, byte counts, and completion-error classes.
- `struct iaa_wq` and `struct iaa_device` are consumed through fields such as `comp_calls`, `decomp_bytes`, `wqs`, and `idxd`; their definitions live in the paired IAA driver code, not this subset.
- `idxd_wq_get_private()` maps a generic workqueue to the driver-private `struct iaa_wq`.
- `seq_file` helpers and `DEFINE_DEBUGFS_ATTRIBUTE()` provide the read/reset file operations.

## Control Flow
- Fast-path helpers like `update_total_comp_calls()` and `update_wq_comp_bytes()` are called by the real crypto path to increment atomics.
- `wq_stats_show()` walks the global `iaa_devices` list under `iaa_devices_lock` and delegates formatting to `device_stats_show()` and `wq_show()`.
- `global_stats_show()` prints only module-wide totals.
- `iaa_crypto_stats_reset()` clears global counters, then walks every device and workqueue to clear hierarchical counters.
- `iaa_crypto_debugfs_init()` creates the root directory plus `global_stats`, `wq_stats`, and `stats_reset`; `iaa_crypto_debugfs_cleanup()` tears them down recursively.

## Dependencies
- Linux debugfs, seq_file, and atomic APIs.
- The IAA driver's global `iaa_devices` list, device lock, and private workqueue/device structures.
- IDXD workqueue infrastructure via `struct idxd_wq`.

## Integration Points
- Meant to be called from the main IAA compression/decompression implementation via the exported update helpers.
- Uses `debugfs_initialized()` so the feature becomes inert when debugfs is unavailable.
- Cooperates with device discovery/removal indirectly through the shared `iaa_devices` list.

## Risks
- There is no null-check around `idxd_wq_get_private()`, so misuse from an uninitialized or foreign workqueue would fault.
- Counter reset and live updates are only loosely synchronized; atomics prevent corruption, but snapshots can still be slightly inconsistent.
- This file assumes the surrounding driver maintains valid list membership while statistics are queried.

## Test/Build Signals
- Build-time inclusion is controlled by `CONFIG_CRYPTO_DEV_IAA_CRYPTO_STATS` through the header shims.
- Runtime signal is the presence of `/sys/kernel/debug/iaa_crypto/{global_stats,wq_stats,stats_reset}`.
- Successful integration should show counters changing after IAA crypto activity and resetting after writing to `stats_reset`.
