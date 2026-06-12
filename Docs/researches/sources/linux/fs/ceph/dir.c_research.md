# Research: sources/linux/fs/ceph/dir.c

## Purpose
This file implements CephFS directory and dentry behavior for the Linux VFS. It handles lookup, readdir, directory seek positions, create/mknod/symlink/mkdir/link/unlink/rename, hidden snapdir operations, dentry lease validation, dentry trimming, directory status reads, dentry hashing, and the file/inode/dentry operation tables for normal directories and snapdirs.

## Important APIs/Data Structures
Externally visible APIs include `ceph_make_fpos()`, `ceph_handle_snapdir()`, `ceph_finish_lookup()`, `ceph_handle_notrace_create()`, `__ceph_dentry_lease_touch()`, `__ceph_dentry_dir_lease_touch()`, `ceph_trim_dentries()`, `ceph_invalidate_dentry_lease()`, `ceph_dentry_hash()`, and the exported operation tables `ceph_dir_fops`, `ceph_snapdir_fops`, `ceph_dir_iops`, `ceph_snapdir_iops`, and `ceph_dentry_ops`.

Key local APIs are `ceph_readdir()`, `__dcache_readdir()`, `ceph_lookup()`, `ceph_mknod()`, `ceph_symlink()`, `ceph_mkdir()`, `ceph_link()`, `ceph_unlink()`, `ceph_rename()`, `ceph_d_revalidate()`, `ceph_d_delete()`, `ceph_d_release()`, and `ceph_d_prune()`. Important state lives in `struct ceph_dentry_info`, `struct ceph_dir_file_info`, `struct ceph_readdir_cache_control`, `struct ceph_mds_request`, `struct ceph_mds_reply_info_parsed`, `struct ceph_mds_reply_dir_entry`, and `struct ceph_lease_walk_control`.

Directory offsets encode either frag/name order or hash order. `OFFSET_BITS`, `OFFSET_MASK`, and `HASH_ORDER` support helpers such as `fpos_frag()`, `fpos_hash()`, `fpos_off()`, and `fpos_cmp()`.

## Control Flow
Each dentry is initialized by `ceph_d_init()`, which allocates `struct ceph_dentry_info`, attaches it to `d_fsdata`, initializes lease tracking, and increments the total-dentry metric. Readdir always emits `.` and `..` first, prepares fscrypt state, then tries a dcache-based fast path when the directory is complete, ordered, not a snapdir, and has `CEPH_CAP_FILE_SHARED`. If the dcache path cannot prove consistency, it falls back to MDS `READDIR` or `LSSNAP` requests, tracks the last emitted name and next offset, handles fragmented directories, and marks the directory complete/ordered when no dentries were released during the scan.

Lookup first handles encryption preparation and local negative lookup for complete directories. Otherwise it sends `LOOKUP` or `LOOKUPSNAP`, requests inode/auth/xattr caps, handles the hidden snapdir name on `-ENOENT`, and finishes by returning a spliced dentry, an error, or `NULL` for the original dentry. Create-like operations allocate a new inode with ACL/security context, prepare an MDS request, request parent locking, set cap drop/unless masks, submit to the auth MDS, and use `ceph_handle_notrace_create()` when older MDS replies lack trace data.

`ceph_unlink()` supports synchronous unlink/rmdir, snap removal, and async unlink when `ASYNC_DIROPS` is enabled and the parent has `CEPH_CAP_FILE_EXCL | CEPH_CAP_DIR_UNLINK` plus a primary dentry lease. Async unlink marks the dentry, registers it in the conflict hash, submits the request, locally decrements link count and deletes the dentry on successful submission, and later clears state or reports failures in `ceph_async_unlink_cb()`. Rename validates flags, snap compatibility, quota realm boundaries, fscrypt constraints, then submits an MDS rename and locally moves the dentry if the reply lacks trace data.

Dentry revalidation first delegates to fscrypt, trusts snapped dentries and snapdir dentries, then checks per-dentry leases or directory-wide shared caps. If neither cache proof is valid and the lookup is not RCU-only, it sends a fresh MDS lookup and records lease hit/miss metrics. Dentry trimming walks the regular and directory lease lists, moves recently referenced entries, expires stale leases, and uses `dput()` to let VFS deletion finish.

## Dependencies
The file depends on VFS dentry/inode/file operations, inode locking, RCU and spinlocks, folios and page cache for readdir cache pointers, fscrypt name handling, Ceph MDS request creation/submission, Ceph capability checks, Ceph quota checks, ACL/security context helpers, snapdir helpers, and Ceph frag/hash utilities. It includes local `super.h`, `mds_client.h`, and `crypto.h`.

## Integration Points
`ceph_dir_fops` wires readdir, llseek, open/release, ioctl, fsync, and locking into VFS directory files. `ceph_snapdir_fops` restricts snapdir behavior to readdir, seek, open, and release. `ceph_dir_iops` wires lookup, permission, getattr/setattr, xattrs, ACLs, mknod, symlink, mkdir, link, unlink/rmdir, rename, create, and atomic open. `ceph_dentry_ops` integrates lease validation, deletion, release, prune, and initialization with the VFS dcache.

The file cooperates closely with `file.c` for `ceph_open()`, `ceph_release()`, and `ceph_atomic_open()`, with `export.c` through `ceph_dentry_hash()`, with MDS client code for all metadata RPCs, and with capability code for cache coherency. Metrics in `mdsc->metric` are updated for dentry totals and lease hits/misses.

## Risks
The readdir path is sensitive to fragmented directory ordering, hash-order offsets, encrypted names, stale cached dentries, and concurrent dentry release. A wrong `ctx->pos`, `last_name`, `next_offset`, or complete/ordered marker can skip entries or repeat entries. Lease validation must avoid renewing from RCU walk and must clear complete directory state when cache trust is lost.

Async unlink assumes enough capabilities to predict success locally; callback failure handling must clear parent completeness, drop uncertain dentries, and mark mapping errors. Create paths must handle quota, ACL/security context lifetime, fscrypt metadata, old MDS no-trace replies, and snapdir read-only rules. Lock ordering around dentry locks, inode locks, `i_ceph_lock`, and MDS client lists is critical because these functions run in VFS paths.

## Test/Build Signals
Build signals include successful compilation with fscrypt, ACL, quota, MDS client, and VFS operation signatures. Runtime signals include correct `ls`/`seekdir` behavior across fragmented directories, dcache readdir fallback on `-EAGAIN`, snapdir lookup and `mkdir/rmdir` snapshot operations, local negative lookups only when a directory is complete, successful encrypted lookup/symlink/rename handling, async unlink conflict waiting, lease hit/miss metrics changing, and directory completeness being cleared when dentries are pruned or invalidated.
