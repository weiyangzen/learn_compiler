# Research: sources/linux/fs/exfat/namei.c

## Purpose

`namei.c` implements exFAT VFS namespace operations: dentry revalidation, case-insensitive hashing/comparison, empty-slot search and directory growth, pathname-to-UTF-16 conversion, create, lookup, unlink, mkdir, rmdir, and rename/move.

## Important APIs/data structures

- Exported operation tables: `exfat_dentry_ops`, `exfat_utf8_dentry_ops`, and `exfat_dir_inode_operations`.
- Public helper: `exfat_find_empty_entry()`.
- Important internal helpers: `exfat_d_revalidate()`, `exfat_d_hash()`, `exfat_d_cmp()`, UTF-8 hash/compare variants, `exfat_search_empty_slot()`, `__exfat_resolve_path()`, `exfat_add_entry()`, `exfat_find()`, `exfat_lookup()`, `exfat_unlink()`, `exfat_mkdir()`, `exfat_check_dir_empty()`, `exfat_rmdir()`, `exfat_rename_file()`, `exfat_move_file()`, and `__exfat_rename()`.
- Key state comes from parent `exfat_inode_info` hints, `exfat_entry_set_cache`, `exfat_dir_entry`, and inode versions.

## Control flow

Lookup converts the incoming qstr to exFAT UTF-16, initializes or validates search hints, scans directory entries through `exfat_find_dir_entry()`, reads the matching file/stream dentry set, validates size and start cluster, counts subdirectories for directories, then builds or reuses a VFS inode. Create and mkdir resolve the name, find/grow an empty dentry set, initialize file/stream/name entries, update parent version/timestamps, build the new inode, and instantiate the dentry. Unlink/rmdir mark dentry sets deleted, update parent and target link state, and unhash the target inode. Rename validates target emptiness when needed, rewrites or moves dentry sets depending on parent and entry-count needs, deletes replaced targets, updates inode hashes, timestamps, and link counts.

## Dependencies

This file depends on VFS dentry/inode operations, NLS/UTF-8 conversion, inode versioning, buffer heads, directory dentry-set APIs, allocation/FAT helpers for directory growth, inode construction/hash helpers, file setattr/getattr helpers, and forced-shutdown state.

## Integration points

The dentry ops are selected by mount charset behavior outside this work item. `inode.c` installs `exfat_dir_inode_operations` for directories. Directory-entry helpers from `dir.c` do raw scanning and mutation, while `nls.c` provides UTF-16 conversion and case folding. `file.c` supplies setattr/getattr entries in the directory inode ops table.

## Risks

Case-insensitive comparisons depend on the upcase table and charset path; inconsistencies can create alias or lookup misses. Negative dentry validity is tied to parent inode version and must be invalidated on create/rename. Directory growth mutates cluster chains and i_size while searching for empty slots. Rename is complex because it may move entries, replace existing files/directories, free replaced directory clusters, and update inode hash positions. `keep_last_dots` changes creation and lookup semantics for trailing periods.

## Test/build signals

Tests should cover case-insensitive lookup, UTF-8 and non-UTF-8 mounts, trailing-dot names, create/mkdir/unlink/rmdir, rename within and across directories, replacing empty directories, long names requiring more entries, directory expansion, negative dentry invalidation, and forced shutdown. Build signals include dentry operation signatures and VFS rename/create prototypes.
