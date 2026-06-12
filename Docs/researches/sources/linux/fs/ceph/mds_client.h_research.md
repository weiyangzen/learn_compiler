# Research: sources/linux/fs/ceph/mds_client.h

## Purpose

`mds_client.h` declares the CephFS MDS client contract used across the kernel Ceph filesystem. It defines client-supported MDS features, parsed reply containers, MDS session state, in-flight request state, quota-realm tracking nodes, pool/snapid helper nodes, the global `struct ceph_mds_client`, and public APIs for session, request, cap, path, map, lease, sync, access-check, and teardown operations.

## Important APIs/Data Structures

- `enum ceph_feature_type` and `CEPHFS_FEATURES_CLIENT_SUPPORTED` advertise the CephFS client feature bits understood by `mds_client.c` session open messages. The list includes reply encoding, lazy cap wanted, multi reconnect, delegated inode numbers, metric collection, alternate names, notify session state, getvxattr, 32-bit retry/forward counters, owner uid/gid, MDS auth caps checks, and subvolume metrics.
- `struct ceph_mds_cap_match` and `struct ceph_mds_cap_auth` model MDS-provided auth cap restrictions by uid, gids, path, fs name, root squash, readable, and writeable permissions.
- `struct ceph_mds_reply_info_in`, `struct ceph_mds_reply_dir_entry`, `struct ceph_mds_reply_xattr`, and `struct ceph_mds_reply_info_parsed` are decoded views into MDS reply payloads, plus allocated fscrypt fields and readdir buffers.
- `CEPH_CAPS_PER_RELEASE` calculates how many cap-release items fit in a page-sized message.
- `struct ceph_mds_session` stores per-rank session state: MDS rank/state/features, TTLs, connection/auth handshake, cap generation and TTL, cap lists, cap release work, dirty/flushing cap lists, renew sequence, request wait/unsafe lists, read-only state, and delegated inode xarray.
- `struct ceph_mds_request` stores one in-flight metadata operation: tid/rbtree node, op, target inode/dentries/paths, parent and resulting inodes, request flags, request args, fscrypt data, credentials and mount idmap, MDS selection hints, cap/dentry release masks, request/reply messages, parsed reply, completions, callbacks, timeout and latency fields, unsafe request linkage, session, retry/forward state, delegated inode, and cap reservations.
- `struct ceph_mds_client` is the global MDS client state under a mounted `ceph_fs_client`: current map, sessions array, waiting lists, stopping state, dirty folio counters, quota realm counters/cache, snap realm trees, request tree and tids, delayed work, cap delayed/flush state, cap reservation pool, dentry leases, metrics, subvolume metrics, snapid map cache, pool permissions, session auth caps, and client nodename.
- Public APIs include MDS client init/destroy/close/sync, request create/submit/wait/do/release, session iteration/opening, cap release/reclaim helpers, access checks, path construction, lease sending, map handlers, cap trimming, async create/conflict waits, and delegated inode helpers.

## Control Flow

The header organizes the MDS client around three main lifetimes. The `ceph_mds_client` lifetime is tied to the filesystem mount and is created by `ceph_mdsc_init()` and destroyed by `ceph_mdsc_destroy()`. Inside it, `ceph_mds_session` objects are registered per MDS rank and are referenced by the session table, active requests, cap lists, metric work, and messenger connections. `ceph_mds_request` objects are allocated per metadata operation and move through request-tree, wait-list, session, reply, unsafe, and completion states.

Requests use `r_req_flags` to communicate lifecycle and encoding state: direct hash validity, aborted, unsafe/safe/result received, readdir prepopulation, parent lock state, async mode, and fscrypt file-field marshaling. Request completions separate normal result completion from safe completion for write ordering and unmount/sync.

Session state is enumerated from NEW through OPENING, OPEN, HUNG, RESTARTING, RECONNECTING, CLOSING, CLOSED, and REJECTED. External users query or advance state through functions declared here; `mds_client.c` owns the actual transitions.

The lock dependency comment near the top documents intended nesting: `session->s_mutex` can nest `mdsc->mutex`; `mdsc->snap_rwsem` is also used in the MDS client; inode Ceph locks can nest snap flush and cap delay locks. This is important because the structures declared here are shared by many surrounding files.

## Dependencies

This header depends on Linux kernel completion, kref, list, mutex, rbtree, spinlock, refcount, utsname, ktime, wait-bit, and VFS inode/dentry types through included or forward-declared kernel headers.

Ceph dependencies include core Ceph types, messenger connections, auth handshakes, MDS map declarations, metric declarations, subvolume metric declarations, and broader CephFS superblock/inode/cap types from `super.h`.

The public prototypes assume integration with cap management, snap realm management, pool permission tracking, fscrypt, quota, debugfs, messenger, and monitor subscription code in neighboring CephFS modules.

## Integration Points

- `mds_client.c` implements nearly all functions and uses every major structure from this header.
- `mdsmap.c` needs the `ceph_mds_client` type while decoding maps and validating mount namespaces.
- `metric.c` consumes `struct ceph_mds_client`, `struct ceph_mds_session`, `check_session_state()`, and session lookup helpers.
- `quota.c` uses `ceph_mds_client`, `ceph_quotarealm_inode`, `quotarealms_count`, `quotarealms_inodes`, `snap_rwsem`, and quota realm functions.
- Other CephFS files use the request APIs to implement VFS metadata operations and use cap/session helpers to integrate inode capabilities with MDS sessions.

## Risks

- Because this header exposes large shared structs, field changes can silently break assumptions in multiple modules. The lock dependency comment should be kept current when adding fields or changing locking.
- `struct ceph_mds_request` owns many references and flags. New request fields must be released in `ceph_mdsc_release_request()` and copied/encoded in the correct retry/replay paths.
- Parsed reply structures contain pointers into message payloads plus separately allocated fscrypt buffers and readdir entries. Callers must respect message lifetime and cleanup rules.
- Session refcounting uses `refcount_inc_not_zero()` and connection callbacks. Misplaced references can race session unregister/free.
- Feature bit arrays in this header are encoded on the wire. Reordering or removing entries can break negotiation; new bits must remain compatible with server expectations.
- `ceph_path_info` free ownership is non-obvious: `path` may point inside a `__getname()` buffer and must be released through `ceph_mdsc_free_path_info()`, not plain `kfree()`.

## Test/Build Signals

- A successful CephFS kernel build validates header consistency with `mds_client.c`, `mdsmap.c`, `metric.c`, `quota.c`, and other CephFS modules.
- Compile configurations with `CONFIG_DEBUG_FS` exercise `struct cap_wait` and debug-only lists.
- Functional signals include successful metadata requests, session reconnect, cap release batching, dentry lease handling, quota realm lookup, metric sending, and MDS auth-cap enforcement.
- Static analysis should pay attention to struct initialization, reference release paths, and lock annotations for objects declared here.
