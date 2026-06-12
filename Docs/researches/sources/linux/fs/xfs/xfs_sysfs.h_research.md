# Research: sources/linux/fs/xfs/xfs_sysfs.h

## Purpose
`xfs_sysfs.h` declares XFS sysfs kobject types and provides small helpers for initializing and deleting XFS kobjects. It defines the common release mechanism used by global, per-mount, stats, log, error, and zoned sysfs objects.

## Important APIs/Data Structures
- External kobject types: `xfs_dbg_ktype`, `xfs_log_ktype`, and `xfs_stats_ktype`.
- `to_kobj(kobject)`: converts a Linux `kobject` to the containing `struct xfs_kobj`.
- `xfs_sysfs_release(kobject)`: completes the embedded completion when the kobject is released.
- `xfs_sysfs_init(kobj, ktype, parent_kobj, name)`: initializes and adds a named kobject under an optional XFS parent.
- `xfs_sysfs_del(kobj)`: deletes, puts, and waits for release completion.
- `xfs_mount_sysfs_init` / `xfs_mount_sysfs_del`: per-mount sysfs lifecycle declarations.

## Control Flow
`xfs_sysfs_init` chooses the parent kobject, initializes the completion, calls `kobject_init_and_add`, and drops the kobject reference if add fails. `xfs_sysfs_del` removes the kobject, drops its reference, and blocks until the release callback completes. This gives callers synchronous teardown semantics for XFS sysfs objects.

## Dependencies
The helpers depend on Linux kobject and completion APIs and on `struct xfs_kobj` embedding both a `struct kobject` and a `struct completion`. They are implemented inline so all sysfs users share identical lifecycle behavior.

## Integration Points
`xfs_sysfs.c` defines the kobject types and implements per-mount sysfs setup/teardown using these helpers. `xfs_super.c` uses `xfs_sysfs_init` and `xfs_sysfs_del` for global stats and debug kobjects during module initialization and exit. Log code can use `xfs_log_ktype` for log sysfs exposure.

## Risks
Every object passed to these helpers must contain a valid `struct xfs_kobj`; using a raw kobject would make `to_kobj` invalid. Deletion waits for completion, so missing or mismatched release callbacks can hang teardown. Callers must delete children before parents to avoid dangling sysfs hierarchy references.

## Test/Build Signals
Build validation should cover users of all declared kobject types, including debug-disabled builds where `xfs_dbg_ktype` is declared but only used under `DEBUG`. Runtime validation includes repeated mount/unmount cycles, module unload after sysfs access, and error-path cleanup when kobject creation fails.
