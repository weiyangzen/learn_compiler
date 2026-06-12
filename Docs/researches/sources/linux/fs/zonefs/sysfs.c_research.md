# Research: sources/linux/fs/zonefs/sysfs.c

## Purpose
This file implements zonefs sysfs support. It creates a global `/sys/fs/zonefs` root and per-mounted-superblock kobjects exposing sequential-zone resource counters.

## Important APIs and Data Structures
- `struct zonefs_sysfs_attr` wraps a sysfs attribute with a zonefs-specific show callback.
- Read-only attributes are `max_wro_seq_files`, `nr_wro_seq_files`, `max_active_seq_files`, and `nr_active_seq_files`.
- `zonefs_sysfs_register`, `zonefs_sysfs_unregister`, `zonefs_sysfs_init`, and `zonefs_sysfs_exit` manage kobject lifecycle.
- `zonefs_sb_ktype` defines the attribute groups, sysfs ops, and release callback.

## Control Flow
Module init creates the global `zonefs` kobject under `fs_kobj`. During mount, `zonefs_sysfs_register` initializes the per-superblock kobject, adds it under the root using the superblock id, and marks it registered. During unmount, `zonefs_sysfs_unregister` deletes and puts the kobject and waits for release completion. Attribute reads dispatch through `zonefs_sysfs_attr_show` to the per-attribute callback.

## Dependencies
The file depends on Linux kobject/sysfs, seq-style `sysfs_emit`, block-derived counters stored in `struct zonefs_sb_info`, and superblock sysfs name setup.

## Integration Points
`super.c` calls register during mount and unregister during unmount; module init/exit call root init/exit. `file.c` and `super.c` maintain the counters exposed here through write-open and active-zone accounting.

## Risks
Kobject lifetime requires waiting for the release completion after unregister and after failed add. Missing the registered flag could double-unregister. Attribute output is read-only but can be transient because counters are atomic and limits can be zero if the hardware reports no limit.

## Test and Build Signals
Build signals include sysfs and kobject APIs. Runtime tests should mount zonefs and confirm the per-superblock sysfs directory appears, attributes read expected values, unregister removes it on unmount, and failed registration unwinds cleanly.
