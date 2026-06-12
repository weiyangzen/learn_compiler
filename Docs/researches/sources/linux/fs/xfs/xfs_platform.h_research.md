# Research: sources/linux/fs/xfs/xfs_platform.h

## Purpose
`xfs_platform.h` is the Linux platform adaptation header for XFS. It gathers kernel headers, defines XFS scalar typedefs, maps configuration options into XFS debug macros, exposes common utility wrappers, and includes core XFS infrastructure headers.

## Important APIs/Data Structures
Important typedefs include `xfs_off_t`, `xfs_ino_t`, `xfs_daddr_t`, `xfs_dev_t`, and `xfs_nlink_t`. `struct xfs_kobj` and `struct xstats` wrap sysfs/statistics state. Macros map tunables such as `xfs_panic_mask`, `xfs_error_level`, and timer defaults to `xfs_params`. Utility helpers include device-id conversion, sorting and stack trace wrappers, 64-bit rounding helpers, `log2_if_power2`, `mask64_if_power2`, assertion macros, realtime-inode predicates, `PTR_FMT`, and `kmem_to_page`.

## Control Flow
This header has mostly compile-time control flow. Kernel config symbols define `DEBUG`, `DEBUG_EXPENSIVE`, `XFS_ASSERT_FATAL`, and `XFS_WARN`. `ASSERT` maps to fatal assertion, warning assertion, or no-op based on debug/warn settings. `XFS_IS_CORRUPT` reports corruption and evaluates true only on unlikely corruption expressions.

## Dependencies
It depends heavily on Linux core headers for memory management, block I/O, VFS, locking, workqueues, ratelimits, xarrays, and architecture utilities. It then includes XFS headers such as types, stats, sysctl, superblock, buffer, messages, drains, and hooks.

## Integration Points
Most XFS source files include this first, including every `.c` file in this work item. It provides shared type vocabulary, logging and assertion access through `xfs_message.h`, realtime configuration behavior, and low-level helpers used throughout mount, recovery, cache, pNFS, and DAX code.

## Risks
Because this header is broad and transitive, changes can rebuild and affect almost all XFS files. Assertion behavior changes with kernel config and can alter whether bugs are fatal, warning-only, or compiled out. `XFS_IS_REALTIME_INODE` compiles to false without `CONFIG_XFS_RT`, so code must not rely on runtime checks in non-RT builds.

## Test/Build Signals
Build signals are configuration matrix coverage for debug, warn, assert fatal, expensive debug, and realtime support. Runtime signals include assertion behavior, corruption reports from `XFS_IS_CORRUPT`, correct device-id conversion, and realtime predicate behavior with and without an RT device.
