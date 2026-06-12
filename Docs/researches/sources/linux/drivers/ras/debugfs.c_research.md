# Research: sources/linux/drivers/ras/debugfs.c

## Purpose
`debugfs.c` owns the shared RAS debugfs root and a small userspace-consumer indicator. It lets RAS subcomponents create files under `/sys/kernel/debug/ras` and lets code query whether a daemon has the `daemon_active` file open.

## Important APIs/Data Structures
- `struct dentry *ras_get_debugfs_root(void)` returns the cached root dentry and is exported GPL.
- `int ras_userspace_consumers(void)` returns the open count for the daemon trace file and is exported GPL.
- `int __init ras_add_daemon_trace(void)` creates `daemon_active`.
- `void __init ras_debugfs_init(void)` creates the root directory.
- Static state: `ras_debugfs_dir` and `atomic_t trace_count`.

## Control Flow
`ras_debugfs_init()` creates the `ras` debugfs directory. `ras_add_daemon_trace()` adds the read-only `daemon_active` file if the root exists. Opening that file increments `trace_count`, uses an empty `single_open()` show function, and releasing it decrements the count.

## Dependencies
This file depends on `CONFIG_DEBUG_FS` being useful at runtime, Linux seq_file/debugfs APIs, and RAS initialization in `ras.c`.

## Integration Points
`cec.c` and `amd/fmpm.c` call `ras_get_debugfs_root()` to create subdirectories. Other RAS code can call `ras_userspace_consumers()` to decide whether userspace tracing consumers are present.

## Risks
`debugfs_create_dir()` and `debugfs_create_file()` failures are minimally handled. `ras_get_debugfs_root()` may return NULL early or when debugfs is unavailable, so callers must tolerate absent debugfs nodes.

## Test/Build Signals
Build requires debugfs and seq_file headers. Runtime signals are the existence of `/sys/kernel/debug/ras/daemon_active`, non-NULL roots for CEC/FMPM debugfs setup, and correct open-count behavior through `ras_userspace_consumers()`.
