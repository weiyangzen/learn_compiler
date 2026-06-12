# Research: sources/linux/drivers/s390/block/dasd_proc.c

## Purpose
`dasd_proc.c` provides the DASD `/proc` interface. It reports configured DASD devices and, when profiling is enabled, exposes aggregate I/O statistics with a write interface for enabling, disabling, and resetting profiling.

## Important APIs/Data Structures
The main proc entries are tracked by `dasd_proc_root_entry`, `dasd_devices_entry`, and `dasd_statistics_entry`. Device listing uses `dasd_devices_seq_ops` with `dasd_devices_show()`, `dasd_devices_start()`, `dasd_devices_next()`, and `dasd_devices_stop()`. Statistics use `dasd_stats_proc_show()`, `dasd_stats_proc_write()`, and `dasd_stats_proc_ops`.

The code reads `struct dasd_device`, `struct dasd_block`, `struct dasd_profile`, `dasd_global_profile`, `dasd_global_profile_level`, and `dasd_max_devindex`.

## Control Flow
The devices seq_file iterates over DASD device indexes and formats each present block device with bus id, discipline, major/minor, disk name, read-only flag, driver state, and block geometry. Statistics display aggregates profile counters into histograms for request size, sectors, times, and other profile arrays.

Writes to the statistics proc file parse simple text commands. They enable profiling on all block devices plus the global profile, disable it, or reset accumulated counters. The helper walks device indexes and skips missing devices.

## Dependencies
This file depends on procfs, seq_file, vmalloc/string parsing, user-copy helpers, DASD devmap lookup, DASD profiling helpers, and the shared state declarations in `dasd_int.h`. It is meaningful only when procfs is configured.

## Integration Points
DASD module init/exit paths call `dasd_proc_init()` and `dasd_proc_exit()`. Administrators and tooling read `/proc/dasd/devices` and `/proc/dasd/statistics`; profile counters are filled elsewhere by the DASD I/O path.

## Risks
The proc output is diagnostic ABI used by scripts, so formatting changes can break tooling. Iteration depends on `dasd_max_devindex` and reference-safe `dasd_device_from_devindex()` behavior. Statistics writes affect all DASD devices globally and can reset or enable counters unexpectedly if parser behavior changes. Missing proc cleanup would leave stale entries.

## Test/Build Signals
Build signals include procfs and seq_file support. Runtime checks include correct listing across online/offline/unformatted devices, sensible major/minor and geometry output, successful `on`, `off`, and `reset` statistics commands, and absence of reference leaks while devices are removed during proc iteration.
