# Research: sources/linux/drivers/scsi/fnic/fnic_debugfs.c

## Purpose

`fnic_debugfs.c` exposes fnic trace buffers, Fibre Channel control-frame traces, and per-adapter statistics through debugfs. It creates the global `fnic/` debugfs directory, a `statistics/` subtree, trace-control files, trace dump files, and per-host stats/reset files.

## Important APIs/Data Structures

- `fnic_debugfs_init()` and `fnic_debugfs_terminate()` create and destroy the global debugfs roots and allocate/free `fc_trc_flag`.
- `fnic_trace_debugfs_init()` / `fnic_trace_debugfs_terminate()` manage `tracing_enable` and `trace`.
- `fnic_fc_trace_debugfs_init()` / `fnic_fc_trace_debugfs_terminate()` manage `fc_trace_enable`, `fc_trace_clear`, `fc_trace`, and `fc_trace_rdata`.
- `fnic_stats_debugfs_init()` / `fnic_stats_debugfs_remove()` create per-host `statistics/host%d/stats` and `reset_stats`.
- `struct fc_trace_flag_type` encodes small selector values used as `inode->i_private` / `file->private_data` markers to multiplex trace-control behavior.
- `struct stats_debug_info` carries generated stats text buffers and the fnic private pointer for stats/debugfs file operations.

## Control Flow

Module setup calls the global debugfs initializer, then trace-specific initializers after trace buffers are created. Trace-control reads use the selector byte to report one of `fnic_tracing_enabled`, `fnic_fc_tracing_enabled`, or `fnic_fc_trace_cleared`. Writes parse an unsigned integer from user space and update the selected global.

Trace file open allocates a `fnic_dbgfs_t`, allocates a vmalloc buffer sized from `trace_max_pages` or `fnic_fc_trace_max_pages`, copies trace data into the snapshot buffer, and stores it in `file->private_data`. Read and lseek operate on that fixed snapshot; release frees it.

Stats file open allocates a `stats_debug_info`, fills a two-page buffer with `fnic_get_stats_data()` and `fnic_get_debug_info()`, and read returns that snapshot. `reset_stats` writes set `fnic->reset_stats`; when nonzero, the driver clears cumulative stats groups while preserving active I/O related first counters via pointer offsets and updates `last_reset_time`.

## Dependencies

This file depends on Linux debugfs, user-copy helpers, `vmalloc`/`vfree`, and fnic trace/stat globals declared through `fnic.h`. It calls external trace providers (`fnic_get_trace_data()`, `fnic_fc_trace_get_data()`) and stats formatters (`fnic_get_stats_data()`, `fnic_get_debug_info()`).

## Integration Points

The global debugfs lifecycle is driven from `fnic_init_module()` and `fnic_cleanup_module()` in `fnic_main.c`. Per-host stats files are created during successful probe and removed during adapter removal. Resetting stats affects counters that are updated from interrupt, FCS, and SCSI paths.

## Risks

The selector scheme relies on `fc_trc_flag` staying allocated while files exist. Debugfs creation return values are not checked, so missing files may not be surfaced as probe failures. Stats reset uses `u64 *` pointer arithmetic over structs containing `atomic64_t`; this assumes layout compatibility and intentionally skips the first field in selected stats structs. Large trace snapshots can fail allocation at open time. Trace-control writes accept any unsigned value, not just boolean values.

## Test/Build Signals

Build coverage should include `CONFIG_DEBUG_FS` paths and the fnic module. Runtime checks are manual/debugfs oriented: verify `/sys/kernel/debug/fnic/trace`, FC trace files, and `statistics/host*/stats` open/read/release cleanly; verify writing `1` to `reset_stats` clears cumulative counters without corrupting active I/O accounting.
