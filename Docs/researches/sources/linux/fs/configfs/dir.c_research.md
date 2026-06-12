# Research: sources/linux/fs/configfs/dir.c

## Purpose
This file implements configfs directory semantics: lookup, mkdir, rmdir, readdir, default groups, subsystem registration, group registration, and dependency pinning. It is the core of configfs object lifecycle management.

## Important APIs/Data Structures
- `configfs_dirent_lock` protects dirent linkage, symlink link counts, and dropping/creating flags alongside inode locks.
- `configfs_subsystem_mutex` serializes root-level subsystem group link/unlink operations.
- `struct configfs_fragment` instances guard item callbacks from racing teardown.
- Public exports include `configfs_register_subsystem()`, `configfs_unregister_subsystem()`, `configfs_register_group()`, `configfs_unregister_group()`, dependency helpers, and default-group helpers.

## Control Flow
Creation starts with `configfs_mkdir()`: it checks that the parent is a ready group directory, allocates a fragment, pins the parent item and owning modules, calls client `make_group()` or `make_item()`, links the object into the configfs hierarchy, marks the parent as `CONFIGFS_USET_IN_MKDIR`, attaches directories and attributes, populates default groups, then marks the new tree ready.

Removal starts with `configfs_rmdir()`: default groups cannot be removed directly. The code checks dependent and symlink counts, recursively marks detachable default children as dropping, marks the fragment dead under `frag_sem`, detaches attributes and default groups, unlinks from the subsystem hierarchy, calls client disconnect/drop hooks, and drops module references.

Lookup only instantiates unpinned attribute dentries and hides directories still in `CONFIGFS_USET_CREATING`. Readdir uses a per-open cursor dirent inserted into the sibling list. Registration functions fake mkdir/rmdir-like flows for kernel-created subsystems and groups.

## Dependencies
The file depends on public configfs item/group/subsystem operations, VFS inode/dentry locking, module refcounting, fsnotify, mount pinning from `mount.c`, inode creation from `inode.c`, attribute creation from `file.c`, and symlink coordination from `symlink.c`.

## Integration Points
Client subsystems integrate through `config_item_type`, `configfs_group_operations`, and exported registration APIs. VFS integrates through `configfs_dir_inode_operations`, `configfs_root_inode_operations`, and `configfs_dir_operations`.

## Risks
The main risks are locking order regressions, recursive default-group attach/detach, exposing partially initialized trees, and mismatched client callbacks during error unwinding. `configfs_depend_item()` is explicitly unsafe from configfs callbacks because it acquires VFS locks outside the normal path.

## Test/Build Signals
Stress tests should cover concurrent mkdir/rmdir, default groups, subsystem unregister while files are open, readdir during mutation, symlink links preventing removal, dependency pins, and error injection in client `make_*`, `populate_attrs`, and default-group creation.
