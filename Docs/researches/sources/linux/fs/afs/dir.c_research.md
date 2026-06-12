# Research: sources/linux/fs/afs/dir.c

## Purpose
`dir.c` implements the main VFS directory surface for AFS: directory open/read, dentry lookup/revalidation, create/link/symlink/mkdir/rmdir/unlink/rename, and writeback of locally cached directory blobs. It bridges Linux directory operations to AFS/YFS fileserver operations while opportunistically keeping a local `folio_queue` directory image coherent when the fileserver data version changes exactly as expected.

## Important APIs and data structures
- `afs_dir_file_operations`, `afs_dir_inode_operations`, `afs_dir_aops`, and `afs_fs_dentry_operations` publish the directory VFS hooks.
- `struct afs_lookup_one_cookie` and `struct afs_lookup_cookie` adapt directory iteration callbacks into FID lookup and lookup-ahead collection.
- `afs_read_dir()` downloads or reuses the directory `dvnode->directory` buffer under `dvnode->validate_lock`.
- `afs_do_lookup()` finds a target FID with `afs_dir_search()`, optionally gathers up to 50 nearby FIDs, and issues `FS.InlineBulkStatus` or `FS.FetchStatus`.
- Operation tables such as `afs_create_operation`, `afs_mkdir_operation`, `afs_unlink_operation`, and `afs_rename_operation` bind VFS operations to RPC issue, success, abort, local edit, and cleanup callbacks.

## Control flow
Directory reads enter through `afs_readdir()`, call `afs_dir_iterate()`, then `afs_read_dir()`. If the directory cache is invalid or unread, `afs_read_single()` performs a single synchronous netfs read, validates AFS directory block magic with `afs_dir_check()`, and marks `AFS_VNODE_DIR_VALID` and `AFS_VNODE_DIR_READ`. Iteration walks 2048-byte directory blocks and emits valid entries while checking name length, extension slots, and block boundaries.

Lookup enters through `afs_lookup()`. It validates the parent vnode, handles `@sys` substitution through `afs_lookup_atsys()`, then calls `afs_do_lookup()`. The fast path searches the local directory hash table. If no inode is cached for the target FID, the code allocates an `afs_operation`, selects either inline bulk status or fetch status, creates/updates inodes, then splices the inode into the dentry.

Mutating operations allocate `afs_operation`, populate vnode slots and expected data-version deltas, issue the synchronous operation, then in `edit_dir` callbacks locally add/remove/update directory entries only if `status.data_version == dv_before + dv_delta`. Rename has extra handling for `RENAME_NOREPLACE`, `RENAME_EXCHANGE`, cross-directory `..` updates, target replacement, and silly-rename of busy non-directory targets.

## Dependencies
This file depends on `internal.h`, `afs_fs.h`, and `xdr_fs.h` for vnode, operation, directory layout, and RPC definitions. It calls local helpers from `dir_search.c`, `dir_edit.c`, `dir_silly.c`, `inode.c`, `file.c`, mountpoint/symlink code, validation, fscache, netfs, and fileserver client stubs. Kernel dependencies include VFS dentries/inodes, `dir_context`, folios, `iov_iter`, fscache, netfs single-read/writeback, rwsems, and dcache primitives.

## Integration points
- VFS calls these hooks through inode/file/dentry operation tables installed by `inode.c`.
- Fileserver RPC dispatch is indirect through `afs_operation_ops` into `fsclient.c` and YFS equivalents.
- Local directory edits use `afs_edit_dir_add()`, `afs_edit_dir_remove()`, `afs_edit_dir_update()`, and `afs_mkdir_init_dir()`.
- Dentry validation stores directory data versions in `dentry->d_fsdata`.
- Busy unlink/rename integrates with `afs_sillyrename()` and `afs_silly_iput()`.
- Directory cache persistence integrates with fscache through `afs_dir_unuse_cookie()` and `afs_dir_writepages()`.

## Risks
Directory coherence relies on exact AFS data-version deltas; unexpected jumps invalidate the local copy and force rereads. RCU dentry validation can race with rename, so rename deliberately drops dentries before RPC completion and updates `d_fsdata` after local edits. Directory parsing must reject corrupt block magic, non-terminated names, unmarked extension slots, and oversized directories. Lookup-ahead is speculative and must not regress metadata around concurrent modifications. Busy target replacement is complex because silly-rename changes dentries before the final server rename.

## Test/build signals
Useful build signals are successful compilation of `fs/afs/dir.o` and no missing references to the operation tables and edit/search helpers. Runtime signals include lookup/readdir working after callback breaks, create/unlink/rename avoiding full directory rereads when the data version increments by one, `@sys` expansion behavior, silly-rename cleanup on final dput, and fscache writeback of valid directory blobs. Tracepoints such as `trace_afs_reload_dir`, `trace_afs_edit_dir`, `trace_afs_lookup`, and directory error traces are important diagnostics.
