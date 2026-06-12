# Research: sources/linux/drivers/scsi/qedi/qedi_debugfs.c

## Purpose

`qedi_debugfs.c` provides qedi's debugfs integration. It creates a driver root, per-host directories, command and seqfile entries for recovery control, completion-queue state, and I/O trace dumping.

## Important APIs/Data Structures

- `qedi_do_not_recover` is a global debugfs-controlled flag used by task-management cleanup logic.
- `qedi_dbg_root` holds the root dentry created for the driver.
- `qedi_debugfs_ops[]` defines three debugfs files: `gbl_ctx`, `do_not_recover`, and `io_trace`.
- `qedi_dbg_fops[]` pairs those entries with generated file operations.
- `qedi_gbl_ctx_show()` dumps status-block producer and driver CQ consumer indexes per fastpath.
- `qedi_io_trace_show()` dumps the circular `qedi_io_log` ring.

## Control Flow

Module initialization calls `qedi_dbg_init()` to create the root. Host setup calls `qedi_dbg_host_init()`, which creates `hostN` and then iterates over `qedi_debugfs_ops[]`, pairing each operation descriptor with the corresponding file operation entry. Reads of `gbl_ctx` and `io_trace` open seqfiles that snapshot driver state under locks. Writes to `do_not_recover` compare the user buffer against `enable` or `disable` and update the global flag.

## Dependencies

The file depends on `qedi.h`, `qedi_dbg.h`, debugfs, seqfile helpers, user-copy helpers, and qedi runtime state such as `fp_array`, `global_queues`, `hba_lock`, `io_trace_lock`, and `io_trace_buf`.

## Integration Points

- Main driver setup passes `qedi_debugfs_ops` and `qedi_dbg_fops` to `qedi_dbg_host_init()`.
- `qedi_fw.c` checks `qedi_do_not_recover` in abort cleanup paths to suppress firmware cleanup and recovery behavior for debugging.
- `qedi_trace_io()` populates the I/O trace ring that `io_trace` reads.

## Risks

- `do_not_recover` is global, not per host, so changing it under one host directory affects all qedi adapters.
- The write handler compares a `__user` buffer with `strncmp` directly, which is unusual for user memory and would be a review focus.
- Debugfs output walks live queue structures and relies on the relevant locks to avoid inconsistent snapshots.

## Test/Build Signals

- Only `CONFIG_DEBUG_FS=y` or `m` builds compile this file.
- Runtime signals are a debugfs root named `qedi`, per-host directories, and readable `gbl_ctx` and `io_trace` entries.
- Writing `enable` or `disable` to `do_not_recover` should change the value returned by reading the same file.
