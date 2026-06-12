# Research: sources/linux/include/linux/pidfs.h

## Purpose
`pidfs.h` declares the pidfs interface, which associates `struct pid` objects with filesystem entries and pidfd files.

## Important APIs/Data Structures
- `pidfs_alloc_file()` allocates a file for a PID and flags.
- `pidfs_init()` initializes pidfs.
- `pidfs_prepare_pid()`, `pidfs_add_pid()`, `pidfs_remove_pid()`, `pidfs_register_pid()`, and `pidfs_free_pid()` manage PID lifecycle integration with pidfs.
- `pidfs_exit()` handles task-exit integration.
- `pidfs_coredump()` is declared under `CONFIG_COREDUMP`.
- `pidfs_dentry_operations` exposes dentry operations for pidfs entries.

## Control Flow
PID allocation prepares and registers pidfs state, task exit and PID freeing remove or update entries, and pidfd allocation can produce a file tied to the PID object. Coredump support can notify pidfs of dump activity when enabled.

## Dependencies
The header forward-declares `struct coredump_params` but relies on `struct pid`, `struct task_struct`, `struct file`, and dentry types through includers. Coredump integration is gated by `CONFIG_COREDUMP`.

## Integration Points
It connects PID management, pidfd file creation, filesystem dentry operations, task exit, and coredump reporting.

## Risks
PID lifetime and filesystem lifetime must stay synchronized to avoid stale dentries or leaked PID references. The declarations lack stubs, so build configurations must only call coredump-specific APIs under the matching config.

## Test/Build Signals
Build signals include pidfs, pidfd, and coredump combinations. Runtime signals include pidfd creation, task exit cleanup, PID reuse without stale filesystem entries, and coredump-related pidfs behavior.
