# Research: sources/linux/drivers/opp/debugfs.c

## Purpose
`debugfs.c` exposes OPP tables and individual OPP attributes under debugfs. It creates the root `/sys/kernel/debug/opp` directory, per-device table directories or symlinks, per-OPP directories, and readonly files for availability, clocks, supplies, interconnect bandwidth, level, latency, and OF node names.

## Important APIs and Data Structures
- `opp_debug_register()` creates the real per-device directory for the first device using an OPP table or a symlink for later devices sharing the same table.
- `opp_debug_unregister()` removes a device debugfs node and migrates the real directory to another sharing device when needed.
- `opp_debug_create_one()` creates one OPP directory and files for `struct dev_pm_opp` fields.
- `opp_debug_remove_one()` recursively removes one OPP directory.
- `opp_migrate_dentry()` renames and reassigns the real table dentry when the original owning device is removed from a shared OPP table.
- `bw_name_read()` and `bw_name_fops` expose interconnect path names through debugfs.
- Important fields are `opp_table->dentry`, `opp_table->dentry_name`, `opp_dev->dentry`, `opp->dentry`, `opp->of_name`, `opp->rates`, `opp->supplies`, and `opp->bandwidth`.

## Control Flow
- `opp_debug_init()` creates the global root at core init time.
- Registering a device calls `opp_set_dev_name()` to derive a stable name from parent and child device names. The first device creates a real directory and stores it in both `opp_dev` and `opp_table`; later devices create symlinks to the stored table directory.
- Creating an OPP chooses a directory name based on the primary clock rate and optional level when a single clock exists, otherwise it uses the available OPP count. It then creates simple debugfs scalar files and delegates clock, supply, and bandwidth subtrees.
- Removing a shared owner detects when `opp_dev->dentry == opp_table->dentry`; if other devices remain, it selects another `opp_device`, removes that device's symlink, renames the old real directory, and updates ownership pointers.

## Dependencies
- Debugfs, device core, OF helpers, interconnect naming, and OPP internal structures from `opp.h`.
- Compiled only when `CONFIG_DEBUG_FS` is enabled; otherwise `opp.h` provides no-op inline functions.

## Integration Points
- `core.c` calls `opp_debug_register()` from `_add_opp_dev()`, `opp_debug_unregister()` from `_remove_opp_dev()`, `opp_debug_create_one()` from `_opp_add()`, and `opp_debug_remove_one()` from `_opp_kref_release()`.
- OF parsing contributes `opp->np`, which becomes the exposed `of_name` string.
- Interconnect paths in `opp_table->paths` are displayed per path through `icc_get_name()`.

## Risks
- Debugfs files point directly at live OPP fields; readers can observe concurrent state changes and depend on OPP lifetime being managed by the core.
- Shared-table migration uses `BUG_ON(!new_dev)` after determining the list is not singular. List corruption or incorrect caller ordering can make removal fatal.
- Directory names based on `_get_opp_count()` for multi-clock/no-rate cases can be less stable than rate-based names.
- `debugfs_change_name()` failure leaves the old directory name in place and only logs an error, which can make shared-table debugfs state misleading.

## Test and Build Signals
- Build with `CONFIG_PM_OPP` and `CONFIG_DEBUG_FS`.
- Runtime inspection should show `/sys/kernel/debug/opp/<device>/opp:*` entries with rate, supply, and bandwidth files matching parsed OPP data.
- Shared OPP table tests should add and remove multiple devices and verify the real directory migrates while symlinks remain valid.
- Interconnect-enabled OPPs should expose `icc-path-*` directories with `name`, `peak_bw`, and `avg_bw`.
