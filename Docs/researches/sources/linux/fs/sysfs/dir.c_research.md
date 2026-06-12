# Research: sources/linux/fs/sysfs/dir.c

## Purpose
`dir.c` implements sysfs directory creation, removal, renaming, moving, and empty mount-point directories. It maps `struct kobject` hierarchy operations onto kernfs directory nodes.

## Important APIs/data structures
Important functions are `sysfs_create_dir_ns()`, `sysfs_remove_dir()`, `sysfs_rename_dir_ns()`, `sysfs_move_dir_ns()`, `sysfs_create_mount_point()`, and `sysfs_remove_mount_point()`. It defines the exported `sysfs_symlink_target_lock`, which synchronizes `kobj->sd` disassociation with symlink users, and `sysfs_warn_dup()` for duplicate-name diagnostics.

## Control flow
`sysfs_create_dir_ns()` selects the parent kernfs node from `kobj->parent->sd` or `sysfs_root_kn`, gets ownership via `kobject_get_ownership()`, and calls `kernfs_create_dir_ns()`. On duplicate names it emits a path-aware warning. `sysfs_remove_dir()` first clears `kobj->sd` under `sysfs_symlink_target_lock`, then removes the kernfs directory if present. Rename and move operations delegate to `kernfs_rename_ns()`. Mount-point creation uses `kernfs_create_empty_dir()` and removal uses `kernfs_remove_by_name_ns()`.

## Dependencies
This file depends on kobjects, kernfs nodes, namespace tags, ownership helpers, spinlocks, allocation for warning paths, and `sysfs_root_kn` from `mount.c`.

## Integration points
Driver core and kobject registration paths use these helpers to instantiate sysfs directories. Symlink code relies on `sysfs_symlink_target_lock` to avoid dereferencing a target `kobj->sd` while removal clears it. Tracefs uses `sysfs_create_mount_point(kernel_kobj, "tracing")` during initialization.

## Risks
The main risk is lifetime synchronization around `kobj->sd`: symlink creators can point at objects they do not own, so removal must clear the pointer under the shared lock. Duplicate path warnings allocate a temporary buffer and may run on error paths. Rename and move operations assume valid existing kernfs nodes.

## Test/build signals
Runtime signals include kobject add/remove churn, namespace-tagged directories, sysfs symlink creation during concurrent object removal, and mount-point creation/removal. Duplicate-name tests should produce warnings without corrupting kernfs state.
