# Research: sources/linux/include/linux/sysctl.h

## Purpose
This header defines the kernel sysctl registration and `/proc/sys` handling interface, including table descriptors, handler function types, common value constants, poll support, namespace-aware roots, and enabled/disabled stubs.

## Important APIs/Data Structures
Important types include `proc_handler`, `struct ctl_table_poll`, `struct ctl_table`, `struct ctl_node`, `struct ctl_table_header`, `struct ctl_dir`, `struct ctl_table_set`, and `struct ctl_table_root`. Handler APIs include string, bool, signed/unsigned integer, min/max, conversion, large bitmap, and static-key handlers. Registration APIs include `register_sysctl()`, `register_sysctl_sz()`, `register_sysctl_init()`, `register_sysctl_mount_point()`, `unregister_sysctl_table()`, `setup_sysctl_set()`, and `retire_sysctl_set()`.

## Control Flow
Subsystems define arrays of `struct ctl_table` and register them under a path. `/proc/sys` read/write operations call the table's proc handler with direction, user buffer, length, and file position. Pollable entries use `ctl_table_poll` and `proc_sys_poll_notify()`. Table headers track registration counts, inodes, RCU-delayed teardown, and namespace-specific roots/sets.

## Dependencies
The header includes list, RCU, waitqueue, rbtree, uid/gid, and UAPI sysctl definitions. It depends on procfs sysctl implementation when `CONFIG_SYSCTL` is enabled.

## Integration Points
It integrates sysctl variables with `/proc/sys`, boot/sysctl argument parsing, namespace-specific sysctl views, ownership/permission callbacks, and subsystem tuning knobs.

## Risks
The top warning notes binary sysctl number stability for exported UAPI values. Handlers must validate ranges through `extra1` and `extra2` where appropriate, respect direction semantics, and avoid use-after-free during unregister. Disabled `CONFIG_SYSCTL` stubs return `NULL` or no-op, so registration success must not be assumed in generic code.

## Test/Build Signals
Build signals include sysctl enabled and disabled builds. Runtime signals include registration visibility under `/proc/sys`, correct min/max conversion behavior, poll notifications, namespace ownership/permission behavior, and clean unregister under concurrent proc access.
