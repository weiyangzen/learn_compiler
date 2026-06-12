# Research: sources/linux/drivers/scsi/snic/snic_debugfs.c

## Purpose
This optional file exposes `snic` debugfs directories, per-host statistics, reset-stat controls, and trace-buffer reads when `CONFIG_SCSI_SNIC_DEBUG_FS` is enabled.

## Important APIs/Data Structures
Global debugfs setup uses `snic_debugfs_init()` and `snic_debugfs_term()`. Per-host stats are managed by `snic_stats_debugfs_init()` and `snic_stats_debugfs_remove()`. File operations include `snic_reset_stats_fops`, `snic_stats_fops` from `DEFINE_SHOW_ATTRIBUTE`, and `snic_trc_fops` from `DEFINE_SEQ_ATTRIBUTE`. It formats `struct snic_stats` and uses `snic_get_trc_data()` for trace output.

## Control Flow
Module/global init creates `/sys/kernel/debug/snic` and a `statistics` subdirectory. Per-host init creates `hostN/stats` and `hostN/reset_stats`. Reading `stats` emits grouped counters. Writing `reset_stats` parses a numeric value, sets reset control, snapshots active I/O into a skip counter, and zeros most statistics. Trace debugfs creates a boolean `tracing_enable` and a sequential `trace` file that emits one formatted trace record per show call.

## Dependencies
The file depends on Linux debugfs, seq_file helpers, user-copy helpers, `snic_glob`, `struct snic_stats`, and trace APIs from `snic_trc.c`. It is conditionally linked by the Makefile under `CONFIG_SCSI_SNIC_DEBUG_FS`.

## Integration Points
`snic_main.c` calls global debugfs setup during global init and per-host stats setup during probe. `snic_trc.c` initializes the trace buffer and calls trace debugfs setup.

## Risks
Debugfs creation return values are not checked, so missing files may only be visible at runtime. `snic_reset_stats_write()` uses `copy_from_user(&buf, ...)` with an address-of-array pointer; it works as the same address but is stylistically fragile. Stats reset uses raw `memset()` over atomic counters, which is acceptable only if readers tolerate transient values.

## Test/Build Signals
Build only covers this file with `CONFIG_SCSI_SNIC_DEBUG_FS`. Runtime signals are creation/removal of debugfs directories, readable `stats`, writable `reset_stats`, functioning trace enable control, and no crashes during host removal while debugfs files are open.
