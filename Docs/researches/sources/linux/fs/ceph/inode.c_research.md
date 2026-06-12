# Research: sources/linux/fs/ceph/inode.c

## Purpose
- Implements CephFS inode lifecycle and metadata assimilation: inode allocation, lookup by Ceph vino, snapdir construction, eviction cleanup, inode operation tables, getattr/setattr/permission, and shutdown.
- Converts MDS reply records into VFS inode state, dentry leases, directory-fragment routing data, xattrs, caps, fscrypt state, inline data, and readdir cache entries.
- Provides deferred inode work for writeback, page invalidation, pending truncation, cap checks, and snap flushing when message-handler paths cannot block.

## Important APIs/Data Structures
- Public entry points include `ceph_new_inode`, `ceph_get_inode`, `ceph_get_snapdir`, `ceph_alloc_inode`, `ceph_free_inode`, `ceph_evict_inode`, `ceph_fill_inode`, `ceph_fill_trace`, `ceph_readdir_prepopulate`, `ceph_inode_set_size`, `ceph_queue_inode_work`, `__ceph_setattr`, `ceph_setattr`, `__ceph_do_getattr`, `ceph_do_getvxattr`, `ceph_permission`, `ceph_getattr`, and `ceph_inode_shutdown`.
- Core state is `struct ceph_inode_info`, embedded `struct inode`, `struct ceph_vino`, `struct ceph_inode_frag`, `struct ceph_mds_reply_info_in`, `struct ceph_mds_reply_info_parsed`, `struct ceph_mds_request`, `struct ceph_cap`, `struct ceph_acl_sec_ctx`, and `struct ceph_readdir_cache_control`.
- Inode ops exported here include `ceph_file_iops`, local symlink ops, and encrypted symlink ops; directory and regular file fops/iops are integrated by assigning externally defined Ceph operation tables.
- Frag tree state is stored in an rb-tree under `i_fragtree` plus `i_fragtree_mutex`; cap/xattr/truncate/open-mode state is guarded mostly by `i_ceph_lock`, `i_truncate_mutex`, and MDS `snap_rwsem`.

## Control Flow
- Creation path: `ceph_new_inode` allocates a VFS inode, prepares ACL/security/fscrypt context, and leaves later MDS reply handling to fill authoritative metadata.
- Lookup/cache path: `ceph_get_inode` uses `iget5_locked` or `inode_insert5` keyed by Ceph vino, with `ceph_set_ino_cb` initializing `i_vino`, `i_ino`, raw iversion, and inode metrics.
- MDS reply path: `ceph_fill_trace` validates reply shape, fixes stale parent references with `ceph_get_reply_dir`, fills parent and target inodes through `ceph_fill_inode`, splices or invalidates dentries, updates leases, and handles lookup/rename/unlink/snapdir cases.
- Inode fill path: `ceph_fill_inode` rejects type/rdev changes, preallocates caps/xattrs/pool namespace, reconciles MDS versions with local dirty caps, updates auth/link/file/xattr/layout/rstat/fscrypt fields, installs VFS ops by inode type, adds caps, fills inline data, queues truncate work, and refreshes frag delegation data.
- Readdir path: `ceph_readdir_prepopulate` maps reply entries to dentries and inodes, handles hash-ordered offsets, updates leases, splices aliases, and optionally stores dentry pointers in directory page-cache folios for readdir caching.
- Attribute paths: `ceph_getattr` computes needed caps from statx request bits and calls `ceph_do_getattr` unless `AT_STATX_DONT_SYNC`; `ceph_setattr` validates VFS/fscrypt/quota rules and delegates to `__ceph_setattr`, which either dirties local caps or sends an MDS `SETATTR` request.
- Deferred work path: `ceph_queue_inode_work` sets a work bit and queues `ceph_inode_work`; the worker drains writeback, invalidation, VM truncate, cap check, and flush-snaps bits before dropping its inode reference.

## Dependencies
- Linux VFS/mm primitives: inode cache helpers, dentries, leases, rwsem/spinlock/mutex APIs, page-cache invalidation/truncation, folios, writeback, xattrs, POSIX ACLs, idmapped setattr, statx, and fscrypt.
- CephFS internals from local headers: `super.h`, `mds_client.h`, `cache.h`, `crypto.h`, capability helpers, quota helpers, snap realms, fscache hooks, MDS request creation/submission, name encryption helpers, and directory/file operation tables.
- Ceph protocol helpers: `linux/ceph/decode.h`, frag operations, legacy layout decoding, cap bitmasks, MDS op codes, and reply structs.

## Integration Points
- Receives MDS metadata through `struct ceph_mds_request` reply parsing and translates it to the VFS inode/dentry cache.
- Coordinates with capability management by adding caps from replies, dirtying local cap state, releasing caps in setattr requests, checking revocation completion, and waking `i_cap_wq`.
- Integrates with the page cache and fscache for inline data, size changes, invalidation, truncation, and writeback.
- Integrates with fscrypt for new inode context preparation, encrypted symlink target decoding, encrypted file-size handling, and read-modify-write truncate payloads.
- Supplies VFS inode operation callbacks for files and symlinks, and delegates directory/file behavior to operation tables defined in other Ceph files.

## Risks
- Metadata freshness depends on subtle cap/version rules; incorrect handling can overwrite newer local dirty state with stale MDS replies or skip needed refreshes.
- Lock ordering is delicate across `i_ceph_lock`, `snap_rwsem`, dentry locks, directory `i_rwsem`, and truncate mutexes; reply handling and blocking work are intentionally separated.
- Dentry splicing, rename handling, and readdir prepopulation can corrupt cache coherency if inode aliases, no-key encrypted names, or directory ordering counters are mishandled.
- Encrypted truncate RMW logic is sensitive to size alignment, object holes, retries on `-EAGAIN`, and correct lifetime of pagelist/page mappings.
- Frag-tree updates affect MDS routing; stale or malformed split/delegation state can send later operations to suboptimal or wrong MDS targets.

## Test/Build Signals
- Build coverage requires the CephFS module to compile with VFS, netfs, fscache, fscrypt, ACL, xattr, and MDS client symbols available.
- Useful runtime signals include successful lookup/create/rename/unlink/readdir/stat/chmod/truncate/symlink flows against CephFS, especially with snapshots, encrypted directories, inline data, quotas, and multi-MDS directory fragmentation.
- Warning/error paths to monitor include inode type/rdev changes, invalid frag splits, failed page invalidation, fscrypt size mismatches, stale shutdown `-ESTALE`, and MDS setattr/getattr failures.
