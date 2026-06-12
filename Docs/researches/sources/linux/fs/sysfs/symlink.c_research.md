# Research: sources/linux/fs/sysfs/symlink.c

## Purpose
`symlink.c` implements sysfs symlink creation, deletion, removal, and rename helpers. It translates kobject-to-kobject links into kernfs links while handling target directory lifetime.

## Important APIs/data structures
Exported functions are `sysfs_create_link()`, `sysfs_create_link_nowarn()`, `sysfs_remove_link()`, and `sysfs_rename_link_ns()`. Non-exported but externally declared `sysfs_create_link_sd()` creates a link under a specified kernfs node, and `sysfs_delete_link()` removes a namespace-tagged link when both source and target kobjects are known. The key synchronization primitive is `sysfs_symlink_target_lock` from `dir.c`.

## Control flow
`sysfs_do_create_link_sd()` validates the name and parent, then takes `sysfs_symlink_target_lock`, checks `target_kobj->sd`, obtains a kernfs reference to it, drops the lock, and calls `kernfs_create_link()`. Duplicate names optionally call `sysfs_warn_dup()`. `sysfs_do_create_link()` resolves a `NULL` source kobject to `sysfs_root_kn` and otherwise uses `kobj->sd`. Deletion with `sysfs_delete_link()` consults the target namespace under the symlink target lock, then removes by name and namespace. Rename locates the existing link by old name and target namespace, verifies it is a link to the expected target kobject, and calls `kernfs_rename_ns()`.

## Dependencies
The file depends on kobjects, kernfs link APIs, namespace tags, security headers, and internal sysfs globals.

## Integration points
Driver core and subsystem code use these helpers to represent relationships between sysfs objects. Group code calls `sysfs_create_link_sd()` for links inside attribute groups. Directory removal in `dir.c` coordinates with this file by clearing `kobj->sd` under `sysfs_symlink_target_lock`.

## Risks
Symlink callers often do not own the target kobject, so `target_kobj->sd` can disappear concurrently. The lock/ref pattern is essential. Rename must verify both kernfs type and target identity to avoid renaming unrelated entries. Plain `sysfs_remove_link()` cannot handle namespace-tagged links as precisely as `sysfs_delete_link()`.

## Test/build signals
Runtime signals include creating links to live and disappearing kobjects, duplicate-link warnings, namespace-aware deletion and rename, links under root sysfs, and group links.
