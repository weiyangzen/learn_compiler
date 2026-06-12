# Research: sources/linux/fs/proc/generic.c

## Purpose
`generic.c` implements generic procfs directory and entry management for non-pid proc entries. It provides registration, lookup, readdir, creation helpers for files/directories/symlinks/seq/single entries, metadata setters, removal, and a simple write adapter.

## Important APIs/Data Structures
Important APIs include `pde_free()`, `proc_alloc_inum()`, `proc_free_inum()`, `proc_lookup_de()`, `proc_lookup()`, `proc_readdir_de()`, `proc_readdir()`, `proc_register()`, `proc_symlink()`, `_proc_mkdir()`, `proc_mkdir_data()`, `proc_mkdir_mode()`, `proc_mkdir()`, `proc_create_mount_point()`, `proc_create_reg()`, `proc_create_data()`, `proc_create()`, `proc_create_seq_private()`, `proc_create_single_data()`, `proc_set_size()`, `proc_set_user()`, `pde_put()`, `remove_proc_entry()`, `remove_proc_subtree()`, `proc_get_parent_data()`, `proc_remove()`, and `proc_simple_write()`. The key data structure is `struct proc_dir_entry`, organized in per-directory red-black trees and protected by `proc_subdir_lock`.

## Control Flow
Creation starts with `__proc_create()`, which resolves slash-separated parent paths, validates the leaf name, allocates and initializes a `proc_dir_entry`, sets ownership from the parent, and propagates force-lookup flags. `proc_register()` allocates a dynamic inode number, inserts the entry into the parent's rb tree under write lock, and updates link counts. Lookup and readdir search or walk that rb tree under read lock while taking PDE references around inode instantiation or dir emission. Removal erases entries under write lock, runs down active users, then drops references; subtree removal walks children depth-first.

## Dependencies
The implementation depends on procfs internals from `"internal.h"`, VFS inode/dentry/file operations, rbtrees, IDA inode-number allocation, seq_file, spinlocks/rwlocks, module infrastructure, and user-copy helpers for `proc_simple_write()`.

## Integration Points
Most root-level proc leaf files in this work item register through helpers from this file, such as `proc_create_single()`, `proc_create_seq()`, and `proc_create()`. Proc root and proc net code use the lookup/readdir operations here for non-pid entries, while pid entries are handled separately in `base.c`.

## Risks
The global `proc_subdir_lock` protects the directory tree, so reference counts must be acquired before dropping it. Duplicate names, numeric names directly under `/proc`, empty names, and `.`/`..` are rejected to preserve proc root semantics. Removal of permanent entries is warned and rejected. Subtree removal must avoid leaking children and must not remove permanent descendants after partial erasure.

## Test/Build Signals
Build signals are procfs core builds with modules and seq_file users. Runtime signals include creating and removing proc entries from drivers, correct lookup and readdir output for nested proc directories, dynamic inode number stability between readdir/stat, permanent entry removal warnings, and simple write handlers receiving a NUL-terminated kernel buffer.
