# Research: sources/linux/fs/sysfs/group.c

## Purpose
`group.c` implements bulk sysfs attribute group management. It creates, updates, removes, merges, unmerges, links, and changes ownership for groups of regular and binary attributes associated with a kobject.

## Important APIs/data structures
Exported APIs include `sysfs_create_group()`, `sysfs_create_groups()`, `sysfs_update_groups()`, `sysfs_update_group()`, `sysfs_remove_group()`, `sysfs_remove_groups()`, `sysfs_merge_group()`, `sysfs_unmerge_group()`, `sysfs_add_link_to_group()`, `sysfs_remove_link_from_group()`, `compat_only_sysfs_link_entry_to_kobj()`, `sysfs_group_change_owner()`, and `sysfs_groups_change_owner()`. Core data is `struct attribute_group`, including `attrs`, `bin_attrs`, `name`, `is_visible`, `is_visible_const`, `is_bin_visible`, and `bin_size`.

## Control flow
`internal_create_group()` validates the kobject, computes directory visibility, optionally creates a named kernfs directory, and calls `create_files()`. `create_files()` iterates attributes, applies visibility callbacks and permission masking, removes old files in update mode, then delegates to `sysfs_add_file_mode_ns()` or `sysfs_add_bin_file_mode_ns()`. On failure it removes already created entries. Group removal locates the group directory, removes all declared files, and removes the directory if named.

Merge/unmerge operate on existing named groups without creating or deleting the directory. Link helpers add or remove sysfs symlinks inside group directories. Ownership changes walk visible attributes and binary attributes, applying `kernfs_setattr()` to the group node and its entries.

## Dependencies
This file depends on kobject ownership, kernfs directory and file APIs, sysfs file helpers, sysfs symlink helpers, attribute visibility callbacks, and `sysfs_symlink_target_lock` for compatibility links to external targets.

## Integration points
Kobject types expose `default_groups`, and driver core commonly calls these helpers during object registration/removal. `sysfs_change_owner()` in `file.c` calls `sysfs_groups_change_owner()` for default groups.

## Risks
Visibility callbacks can make an entire named group invisible using `SYSFS_GROUP_INVISIBLE`, so update paths must handle groups that were not previously created. Permission bits are masked to `0664` plus `SYSFS_PREALLOC`; invalid modes only warn before masking. Error unwinding must remove partial groups without deleting unrelated files. Compatibility symlinks reference targets not owned by the caller and require target lifetime synchronization.

## Test/build signals
Useful signals include default group creation/removal, visibility updates, binary attribute sizing, partial creation failure unwinds, merge/unmerge behavior, group symlink creation, and owner changes on visible and invisible entries.
