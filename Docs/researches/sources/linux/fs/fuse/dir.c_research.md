# Research: sources/linux/fs/fuse/dir.c

## Purpose

`dir.c` implements the FUSE VFS-facing namespace layer: dentry lifetime and revalidation, lookup, creation, unlink, rename, link, directory open/release/fsync/ioctl, symlink reads, permission checks, attribute updates, and setattr/getattr plumbing. It translates VFS inode/dentry operations into FUSE protocol requests such as `FUSE_LOOKUP`, `FUSE_CREATE`, `FUSE_MKNOD`, `FUSE_MKDIR`, `FUSE_SYMLINK`, `FUSE_UNLINK`, `FUSE_RENAME`, `FUSE_GETATTR`, `FUSE_STATX`, `FUSE_SETATTR`, `FUSE_ACCESS`, `FUSE_READLINK`, `FUSE_OPENDIR`, and `FUSE_FSYNCDIR`.

## Important APIs and data structures

- `struct dentry_bucket` and private `struct fuse_dentry` maintain optional timeout-ordered dentry invalidation trees, keyed by dentry pointer hash and guarded by per-bucket spinlocks.
- `fuse_dentry_operations` wires `.d_revalidate`, `.d_delete`, `.d_init`, `.d_release`, and `.d_automount` into the VFS.
- `fuse_dir_inode_operations`, `fuse_common_inode_operations`, and `fuse_symlink_inode_operations` publish directory, non-directory, and symlink inode methods.
- `fuse_dir_operations` publishes directory file operations, including `fuse_readdir()` from another FUSE source file.
- `fuse_lookup_name()`, `fuse_valid_type()`, `fuse_invalid_attr()`, `fuse_update_attributes()`, `fuse_do_setattr()`, `fuse_set_nowrite()`, `fuse_release_nowrite()`, `fuse_flush_times()`, `fuse_allow_current_process()`, `fuse_init_common()`, `fuse_init_dir()`, and `fuse_init_symlink()` are exported through `fuse_i.h` for use by inode, file, notification, and mount code.
- Creation paths build optional FUSE init extensions with `get_security_context()`, `get_create_supp_group()`, `get_create_ext()`, and `free_ext_value()`.
- Attribute paths use `struct fuse_attr`, `struct fuse_attr_out`, `struct fuse_statx`, `struct fuse_setattr_in`, `struct iattr`, `struct kstat`, and FUSE timeout helpers.

## Control flow

Dentry setup starts in `fuse_dentry_init()`, which allocates `struct fuse_dentry`, initializes the dentry epoch to stale, and lets `fuse_dentry_release()` later remove it from the invalidation tree. When `inval_wq` is enabled, `fuse_dentry_settime()` inserts dentries into an RB tree ordered by expiration; `fuse_dentry_tree_work()` periodically marks expired dentries for delete and disposes unused entries.

Lookup and revalidation flow through `fuse_dentry_revalidate()` and `fuse_lookup()`. A cached dentry is invalid if its epoch predates the connection epoch, the inode is bad, the entry timeout expired, or VFS flags require revalidation. Positive expired dentries are re-looked-up with `FUSE_LOOKUP`; matching node IDs refresh attributes and entry timeout, while mismatches queue a FORGET for the returned node and invalidate the dentry. A fresh lookup uses `fuse_lookup_name()`, validates the returned attributes, creates or finds an inode via `fuse_iget()`, and installs it with `d_splice_alias()`.

Creation routes use either atomic create-open (`fuse_create_open()`) or separate create plus optional open fallback. `fuse_mknod()`, `fuse_create()`, `fuse_tmpfile()`, `fuse_mkdir()`, and `fuse_symlink()` build protocol arguments, optionally attach security and supplementary-group extensions, call `fuse_simple_request()` or `fuse_simple_idmap_request()`, and then install successful replies with `create_new_entry()` or `create_new_nondir()`.

Mutation paths invalidate cache aggressively. `fuse_unlink()` and `fuse_rmdir()` send remove requests, call `fuse_entry_unlinked()`, update parent directory state through `fuse_dir_changed()`, and mark target dentries stale. `fuse_rename_common()` handles `FUSE_RENAME` and `FUSE_RENAME2`, updates source and target dentries, handles exchange/replace semantics, and invalidates affected directory attributes. `fuse_link()` sends `FUSE_LINK` and creates a new dentry for the linked inode.

Attribute and permission flow is split between local caching and server requests. `fuse_getattr()` delegates to `fuse_update_get_attr()`, which uses cached attributes unless the request mask or timeout requires `fuse_do_getattr()`/`fuse_do_statx()`. `fuse_permission()` enforces mount ownership via `fuse_allow_current_process()`, refreshes stale mode/owner attributes when needed, uses local `generic_permission()` for `default_permissions`, and otherwise sends `FUSE_ACCESS` for access-style checks. `fuse_do_setattr()` converts `struct iattr` to `FUSE_SETATTR`, serializes truncation/writeback with `FUSE_NOWRITE`, handles DAX layout breaks, kills privilege bits when negotiated, updates inode attributes, and invalidates page cache on size changes.

Symlink and directory file paths are thinner. `fuse_get_link()` either uses cached page-cache symlinks or sends `FUSE_READLINK`. `fuse_dir_open()` sends `FUSE_OPENDIR`, applies stream/nonseekable flags, and invalidates directory page cache unless `FOPEN_KEEP_CACHE` is returned. Directory fsync sends `FUSE_FSYNCDIR` unless disabled by `-ENOSYS`; directory ioctls require protocol minor 18 or newer.

## Dependencies

This file depends on `fuse_i.h` for core connection, mount, inode, file, and request definitions. It calls request transport helpers such as `fuse_simple_request()`, `fuse_simple_idmap_request()`, `fuse_alloc_forget()`, `fuse_queue_forget()`, `fuse_iget()`, `fuse_change_attributes()`, and file helpers including `fuse_do_open()`, `fuse_release_common()`, and `fuse_fsync_common()`. It uses Linux VFS APIs for dentries, inodes, idmapped mounts, xattrs, POSIX ACLs, LSM security contexts, folios, page cache invalidation, and permission checking.

## Integration points

- `inode.c` installs these operations from `fuse_init_inode()`, `fuse_init_common()`, `fuse_init_dir()`, and `fuse_init_symlink()`, and uses `fuse_lookup_name()` for export and parent lookup flows.
- `file.c` supplies open/release/fsync/writeback helpers used by directory open, fsync, and setattr serialization.
- FUSE notification code can call `fuse_reverse_inval_entry()` to invalidate parent/dentry state by node ID and name.
- Mount/init code calls `fuse_dentry_tree_init()`, `fuse_dentry_tree_cleanup()`, and schedules `fuse_epoch_work()` when global epoch invalidation is needed.
- User-visible behavior is exposed through VFS syscalls: path lookup, create/unlink/rename/link, chmod/chown/truncate, stat/statx, access, readlink, opendir/readdir, fsyncdir, and directory ioctl.

## Risks

- Cache coherency is subtle because dentry timeout, inode attribute timeout, connection epoch, writeback cache, and server notifications all overlap.
- Error handling must queue FORGET exactly when a lookup count was acquired but no kernel inode keeps it; leaks or double-forgets would desynchronize kernel and userspace lookup counts.
- `fuse_do_setattr()` has high concurrency risk around truncation, writeback, DAX layout invalidation, local ctime/mtime trust, and page-cache invalidation.
- Permission behavior depends strongly on `default_permissions`, `allow_other`, idmapped mount support, POSIX ACL negotiation, and stale attributes.
- `-ENOSYS` feature fallback flags such as `no_access`, `no_fsyncdir`, `no_create`, and `no_rename2` persist on the connection and can change later control flow.
- The dentry invalidation workqueue is optional and time-based; incorrect timeout conversion or RB-tree removal can leave stale dentries cached or produce unnecessary revalidation churn.

## Test/build signals

- Build signals: this file must compile with VFS, security, ACL, idmapped mount, folio, and FUSE protocol structs from the kernel tree; duplicate or mismatched prototypes against `fuse_i.h` would fail quickly.
- Namespace tests should exercise lookup timeout expiry, negative dentries, readdirplus advice, stale inode generation/type detection, and node ID reuse.
- Mutation tests should cover create/open fallback, mknod/mkdir/symlink/tmpfile, unlink/rmdir, rename with flags/exchange, hardlink, and server `-ENOSYS` fallbacks.
- Attribute tests should cover stat/statx cache masks, chmod/chown/truncate, open `O_TRUNC`, writeback-cache size updates, DAX truncate, and interrupted setattr invalidation.
- Permission tests should vary `default_permissions`, `allow_other`, idmapped mounts, POSIX ACLs, and `FUSE_ACCESS` support.
- Directory and symlink tests should verify `FUSE_OPENDIR`/`FUSE_RELEASEDIR`, `FUSE_FSYNCDIR`, protocol-version-gated directory ioctl, cached and uncached `READLINK`, and dentry invalidation workqueue behavior.
