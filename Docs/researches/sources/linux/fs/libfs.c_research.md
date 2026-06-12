# Research: sources/linux/fs/libfs.c

## Purpose
This file is a library of generic VFS helpers for simple, pseudo, in-memory, casefolded/encrypted, and special-purpose filesystems. It supplies common directory iteration, simple inode operations, pseudo-superblock setup, buffer transaction helpers, simple attributes, exportfs helpers, fsync/direct-I/O stubs, anonymous inode helpers, case-insensitive matching, i_version handling, direct-write fallback, stashed dentries, and creation helpers.

## Important APIs/Data Structures
Major exported APIs include `simple_getattr()`, `simple_statfs()`, `simple_lookup()`, `simple_dir_operations`, `simple_offset_*()`, `simple_recursive_removal()`, `init_pseudo()`, `simple_link()`, `simple_unlink()`, `simple_rmdir()`, `simple_rename()`, `simple_setattr()`, `simple_fill_super()`, `simple_pin_fs()`, buffer and transaction helpers, `simple_attr_*()`, generic file-handle helpers, `noop_fsync()`, `alloc_anon_inode()`, `simple_symlink_inode_operations`, `make_empty_dir_inode()`, casefold/fscrypt dentry helpers, `inode_maybe_inc_iversion()`, `inode_query_iversion()`, `direct_write_fallback()`, and stashed dentry helpers.

## Control Flow
The file groups independent helper families. Dcache-backed directory operations maintain cursor dentries for readdir/lseek. Offset directory operations use a maple tree to assign stable offsets and preserve them through rename and exchange. Recursive removal walks down positive dentries, marks directories dead, invalidates victims, sends fsnotify delete events, and unwinds upward. Pseudo filesystems use `init_pseudo()` to install fs_context operations and `pseudo_fs_fill_super()` to create a root inode. Buffer/transaction helpers copy between user buffers and kernel memory with position accounting. Simple attribute helpers serialize formatted get/set callbacks through a mutex.

## Dependencies
Dependencies span core VFS and dcache APIs, page cache and ram aops, exportfs, mount/pseudo-fs support, fsnotify, unicode casefolding, fscrypt, pidfs/nsfs-style stashed operations, uaccess, maple tree offset contexts, and generic file locking/lease helpers.

## Integration Points
Many filesystems import these helpers instead of writing boilerplate. kernfs uses `simple_statfs()`, `ram_aops`, `simple_inode_init_ts()`, `kfree_link()`, and empty-directory helpers. procfs/debugfs-style files use `simple_transaction_*()` and `simple_attr_*()`. Exportable simple filesystems use `generic_encode_ino32_fh()`, `generic_fh_to_dentry()`, and `generic_fh_to_parent()`. Casefolded or encrypted filesystems call `generic_set_sb_d_ops()` during mount.

## Risks
These helpers encode assumptions that are only valid for simple filesystems: negative dentries may be discarded, directory contents may be dcache-resident, and recursive removal assumes appropriate directory locking. Offset directory support depends on callers updating the maple tree on create/remove/rename. `direct_write_fallback()` must preserve O_DIRECT semantics by flushing and invalidating buffered fallback pages. i_version barriers are subtle and pair with querying observers.

## Test/Build Signals
Build coverage is broad across VFS, pseudo-fs, unicode, fscrypt, and exportfs configurations. Runtime signals include stable simple directory readdir offsets, correct recursive deletion notifications, pseudo filesystem mount creation, robust simple attr read/write formatting, valid file-handle export/import, correct case-insensitive comparisons, monotonic queried i_version behavior, and no stale stashed dentries after prune.
