# Research: sources/linux/fs/ocfs2/xattr.c

## Purpose
This file implements OCFS2 extended attribute support for user, trusted, security, and POSIX ACL xattr namespaces. It handles listing, lookup, create, replace, remove, security initialization, ACL/security setup, refcount attachment, and reflink propagation for xattrs stored inline in dinodes, in standalone xattr blocks, or in indexed xattr bucket trees.

## Important APIs and Data Structures
- Exported VFS-facing handlers: `ocfs2_xattr_user_handler`, `ocfs2_xattr_trusted_handler`, `ocfs2_xattr_security_handler`, and `ocfs2_xattr_handlers`.
- Exported operations: `ocfs2_listxattr()`, `ocfs2_xattr_get_nolock()`, `ocfs2_xattr_set()`, `ocfs2_xattr_set_handle()`, `ocfs2_xattr_remove()`, `ocfs2_init_security_get()`, `ocfs2_init_security_set()`, `ocfs2_calc_security_init()`, `ocfs2_calc_xattr_init()`, `ocfs2_xattr_attach_refcount_tree()`, `ocfs2_reflink_xattrs()`, and `ocfs2_init_security_and_acl()`.
- `struct ocfs2_xattr_bucket` wraps the multiple buffer heads that form one xattr bucket and records the owning inode plus block count.
- `struct ocfs2_xattr_set_ctxt` carries the active journal handle, metadata/data allocation contexts, deferred deallocation context, and set abort state across the write path.
- `struct ocfs2_xattr_info` describes the requested namespace/name/value tuple.
- `struct ocfs2_xattr_search` records the current search result across inode-body and xattr-block/bucket storage, including the header, entry, backing buffer, bucket, and not-found state.
- `struct ocfs2_xa_loc` and `struct ocfs2_xa_loc_operations` abstract xattr entry mutation across inline/block storage and bucket storage. This lets common code such as `ocfs2_xa_set()` reuse entry insertion, removal, space checking, journaling, and value-buffer setup logic.
- `struct ocfs2_xattr_value_buf` is used for external value trees and ties a value root to the buffer and journal access function that protect it.

## Control Flow
- Listing begins in `ocfs2_listxattr()`: it checks feature flags, locks the inode, takes `ip_xattr_sem` for read, lists inline inode xattrs, then lists external block xattrs. Indexed xattr blocks are traversed through `ocfs2_xattr_tree_list_index_block()` and bucket iteration.
- Get operations use `ocfs2_xattr_get()`, which locks the inode and xattr semaphore, then delegates to `ocfs2_xattr_get_nolock()`. The no-lock path searches inline xattrs first via `ocfs2_xattr_ibody_get()` and falls back to external xattr blocks via `ocfs2_xattr_block_get()`. Large non-local values are copied from value extents by `ocfs2_xattr_get_value_outside()`.
- Set operations enter through `ocfs2_xattr_set()`. The function locks the inode for write, scans inline and external locations, validates `XATTR_CREATE`/`XATTR_REPLACE`, prepares refcounted values when needed, flushes truncate logs, reserves metadata/clusters and journal credits, starts a transaction, and delegates to `__ocfs2_xattr_set_handle()`.
- `__ocfs2_xattr_set_handle()` attempts to store new values inline first. If inline storage fails with `-ENOSPC`, it uses external xattr block storage. If an attribute moves between inline and block storage, the old copy is removed after extending the transaction.
- External xattr blocks start as simple block-local headers. When full, `ocfs2_xattr_create_index_block()` converts the block into an indexed root and moves entries into buckets. Bucket writes may defragment a bucket, split buckets, add new clusters, or extend the xattr tree.
- Removal through `ocfs2_xattr_remove()` frees all inline and external xattr value trees, handles refcount metadata if the inode is refcounted, frees the xattr block allocation, clears xattr feature flags, and schedules deallocations/truncate-log flushing.
- Reflink support copies inline xattrs, unindexed block xattrs, or indexed bucket-tree xattrs into the new inode, increases refcounts for shared external values, and can omit security and ACL xattrs when `preserve_security` is false.
- Security initialization uses LSM callbacks through `security_inode_init_security()`. It can either collect security xattr data for the caller's pre-reserved transaction or set xattrs immediately.

## Dependencies
- Kernel xattr, security, capability, buffer-head, page-cache, sorting, and journaling infrastructure.
- OCFS2 internals for dinodes, xattr block formats, feature flags, cluster allocation, metadata allocation, truncate logs, refcount trees, extent trees, caching, locking, and tracepoints.
- POSIX ACL integration through `nop_posix_acl_access`, `nop_posix_acl_default`, and OCFS2 ACL setup helpers.
- On-disk constants and structures from `ocfs2_fs.h`, plus helpers from `alloc.h`, `journal.h`, `suballoc.h`, `refcounttree.h`, `acl.h`, and related OCFS2 headers.

## Integration Points
- VFS xattr dispatch uses the exported `xattr_handler` array and namespace-specific get/set callbacks.
- File creation paths use `ocfs2_calc_xattr_init()`, `ocfs2_calc_security_init()`, and `ocfs2_xattr_set_handle()` to reserve enough credits and install initial ACL/security xattrs inside an existing transaction.
- Reflink paths call `ocfs2_reflink_xattrs()` and later `ocfs2_init_security_and_acl()` when security should not be preserved.
- Inode teardown calls `ocfs2_xattr_remove()` to release value extents, xattr blocks, and feature bits.
- Refcount and CoW paths call `ocfs2_xattr_attach_refcount_tree()` and related helpers to mark external xattr values as refcounted.

## Risks
- The file is transaction- and lock-order sensitive. Set/remove paths combine inode locks, `ip_xattr_sem`, allocator locks, truncate-log locks, and refcount-tree locks.
- Xattr storage is multi-form. Bugs in moving attributes between inline, block, and bucket-tree storage can duplicate entries, leak clusters, or leave inconsistent feature flags.
- Bucket storage relies on sorted hashes, bucket split positions, free-space accounting, and no-cross-block name/value placement. Hash collision handling returns `-ENOSPC` for a bucket filled by one hash value.
- Error recovery deliberately leaks some clusters in partial external value truncate/grow cases to preserve xattr metadata consistency. This is safer than corrupting entries but creates space-leak risk under rare failures.
- Many bounds checks are present for corrupt headers, inline sizes, and entry offsets, but indexed bucket paths still depend on on-disk counts and offsets staying coherent.
- Refcounted xattrs add special CoW and allocator preparation before normal set/remove work; insufficient credits or missed bucket re-journaling can corrupt metaecc or refcount state.

## Test and Build Signals
- Builds with OCFS2 xattr support and depends on OCFS2 core compilation plus xattr/security/ACL kernel APIs.
- Useful runtime signals include successful `getfattr`/`setfattr` for `user.*`, `trusted.*`, and `security.*`, correct `listxattr()` sizing and `-ERANGE`, and correct behavior with `nouser_xattr`.
- Coverage should include small inline values, values larger than `OCFS2_XATTR_INLINE_SIZE`, external block conversion to indexed buckets, bucket defragment/split, remove paths, refcounted/reflinked files, and preserve-security versus non-preserve-security reflinks.
- Corruption tests should exercise invalid inline sizes, bad entry counts, invalid offsets, and indexed xattr tree records to confirm `-EFSCORRUPTED` or logged errors rather than unsafe memory access.
