# Research: sources/linux/drivers/greybus/debugfs.c

## Purpose

This file owns the shared Greybus debugfs root directory. It provides a small central service so Greybus components can create their own debugfs entries beneath `greybus`.

## Important APIs/Data Structures

- `gb_debug_root` is the process-global `struct dentry *` for the top-level debugfs directory.
- `gb_debugfs_init()` creates `/sys/kernel/debug/greybus`.
- `gb_debugfs_cleanup()` recursively removes the root and clears the stored pointer.
- `gb_debugfs_get()` returns the root dentry and is exported for other Greybus modules.

## Control Flow

The Greybus core calls `gb_debugfs_init()` before registering the bus. Other files, such as the SVC and ES2 transport paths, call `gb_debugfs_get()` when creating per-device debugfs files. Core teardown calls `gb_debugfs_cleanup()` after bus and host-device teardown, which recursively removes remaining children.

## Dependencies

This file depends on Linux debugfs and Greybus declarations from `<linux/greybus.h>`. It intentionally does not know about individual Greybus devices; child lifetime is managed by the components creating child entries.

## Integration Points

`svc.c` creates per-SVC and power-monitor debugfs directories under this root. `es2.c` creates APB log controls under the same root. Any Greybus transport or protocol module can use `gb_debugfs_get()` as a shared anchor.

## Risks

`debugfs_create_dir()` failures are not propagated, matching debugfs conventions but meaning callers must tolerate `NULL` or error dentries. Child users must not assume debugfs exists or that reads are stable during device removal. Cleanup is recursive, so stale child dentries are removed even if the child owner did not explicitly clean them up first.

## Test/Build Signals

Build signal is the exported `gb_debugfs_get()` symbol resolving for Greybus users. Runtime signal is the presence of `/sys/kernel/debug/greybus` when debugfs is mounted and Greybus is enabled. Teardown should remove the directory without dangling child entries or warnings.
