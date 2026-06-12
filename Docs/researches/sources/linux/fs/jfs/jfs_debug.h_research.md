# Research: sources/linux/fs/jfs/jfs_debug.h

## Purpose
This header centralizes JFS debug logging, assertion, procfs, and statistics macros. It makes debug and statistics support compile away when their Kconfig options are disabled.

## Important APIs/Data Structures
The header defines `PROC_FS_JFS` when procfs and either debug or statistics support are enabled. It declares `jfs_proc_init`, `jfs_proc_clean`, `jfsloglevel`, `jfs_txanchor_proc_show`, and statistics proc-show functions under the relevant guards. It defines `ASSERT`, `jfs_info`, `jfs_debug`, `jfs_warn`, `jfs_err`, and statistics macros `INCREMENT`, `DECREMENT`, and `HIGHWATERMARK`.

## Control Flow
With `CONFIG_JFS_DEBUG`, logging macros compare `jfsloglevel` to named thresholds and call `printk`. Without debug, logging and `ASSERT` compile to no-ops. The lower-case `assert` macro always prints a critical BUG location and calls `BUG()` when its condition is false.

## Dependencies
The header depends on kernel logging and BUG infrastructure, `seq_file` declarations for proc show functions, and Kconfig symbols `CONFIG_PROC_FS`, `CONFIG_JFS_DEBUG`, and `CONFIG_JFS_STATISTICS`.

## Integration Points
JFS implementation files include this header for diagnostics and statistics counters. `jfs_debug.c` implements procfs setup when `PROC_FS_JFS` is defined. Allocation map code uses both silent `ASSERT` and fatal `assert` patterns.

## Risks
`ASSERT` disappears in non-debug builds, while `assert` remains fatal, so callers must choose intentionally. Logging side effects in macro arguments should be avoided because disabled macros do not evaluate them. Statistics macros also disappear completely when disabled.

## Test/Build Signals
Builds should verify debug-off code has no references to `jfsloglevel`, debug-on code exposes logging, and statistics-on code links proc show functions. Runtime debug testing can adjust `/proc/fs/jfs/loglevel` and observe gated messages.
