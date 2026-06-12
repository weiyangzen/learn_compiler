# Research: sources/linux/fs/ceph/caps.c

## Purpose

`caps.c` implements CephFS capability management. Capabilities are MDS-issued permissions for inode metadata and file data. This file tracks cap allocation, issued/wanted/used/dirty state, delayed release, cap flushing, cap-snap flushing, MDS cap message encoding/handling, cap reference acquisition/release, fsync/write_inode metadata flushes, open-mode accounting, and release records embedded in MDS requests.

## Important APIs and Data Structures

- `struct ceph_cap` represents one inode capability from one MDS session. It stores MDS id, cap id, issued/implemented/wanted bits, sequence values, generation, session list linkage, and inode rbtree linkage.
- `struct ceph_inode_info` fields are central: `i_caps`, `i_auth_cap`, cap ref counters, `i_dirty_caps`, `i_flushing_caps`, `i_cap_flush_list`, `i_cap_snaps`, delayed/dirty/flushing list items, head snap context, max-size fields, and open-mode counters.
- `struct ceph_cap_flush` tracks a dirty metadata flush or capsnap flush by tid across global MDS-client and per-inode lists.
- `struct cap_msg_args` is the local marshaling structure used by `encode_cap_msg()` for `CEPH_MSG_CLIENT_CAPS`.
- Public entry points include `ceph_caps_init()`, `ceph_caps_finalize()`, `ceph_reserve_caps()`, `ceph_get_cap()`, `ceph_put_cap()`, `ceph_add_cap()`, `ceph_check_caps()`, `ceph_try_get_caps()`, `ceph_get_caps()`, `ceph_put_cap_refs()`, `ceph_put_wrbuffer_cap_refs()`, `ceph_handle_caps()`, `ceph_fsync()`, `ceph_write_inode()`, release encoders, and purge helpers.

## Control Flow

- Cap object allocation is pooled by `ceph_reserve_caps()`, `ceph_get_cap()`, `ceph_put_cap()`, and `ceph_unreserve_caps()`. Counts must satisfy `total == used + reserved + available`.
- `ceph_add_cap()` inserts or updates a cap under an MDS session, updates auth-cap ownership, snap realm, issued/implemented bits, wanted bits, cache-generation side effects, and wakes waiters.
- Capability availability queries flow through `__ceph_caps_issued()`, mask helpers, `__ceph_caps_used()`, file-wanted and wanted calculators. These combine issued caps, validity checks, open modes, active refs, dirty buffers, directory completeness, and lazy/cache state.
- Cap ref acquisition uses `try_get_cap_refs()` underneath `ceph_try_get_caps()` and `__ceph_get_caps()`. It checks pool permissions, file locks, pending truncates, max-size limits, pending cap snaps, session readonly state, stale sessions, and wait queues. Successful acquisition calls `ceph_take_cap_refs()`.
- Dirty metadata is marked with `__ceph_mark_dirty_caps()`, which moves the inode to the auth session's dirty list, preallocates a `ceph_cap_flush`, ensures a head snap context, and schedules delayed cap checks.
- `ceph_check_caps()` is the main reconciliation loop. It computes wanted/used/issued/revoking/retain bits, tries cache invalidation on cache revokes, decides whether to ack revokes, flush dirty caps, request max-size changes, flush capsnaps, or update wanted caps, then sends cap messages through `__prep_cap()` and `__send_cap()`.
- Cap flushing assigns tids in `__mark_caps_flushing()`, encodes messages with `encode_cap_msg()`, and removes flush records when `handle_cap_flush_ack()` receives MDS acknowledgement.
- Snapshot metadata flushing uses `ceph_flush_snaps()`, `__ceph_flush_snaps()`, `__send_flush_snap()`, `handle_cap_flushsnap_ack()`, and capsnap removal helpers. Dirty data pages and sync writers must complete before cap-snap metadata can be flushed.
- `ceph_fsync()` first waits for file data writeback, then for non-file-write metadata caps and unsafe MDS requests. `ceph_write_inode()` either waits for cap flushes during sync writeback or queues a front-of-list cap flush.
- Incoming MDS messages are decoded by `ceph_handle_caps()`, which dispatches to grant/revoke, flush ack, flushsnap ack, truncation, export, or import handlers. Grant/import paths may update inode mode, ownership, xattrs, layout, size, max size, inline data, dirstats, fscrypt metadata, and cap bits.
- Cap releases are handled by delayed cap scanning, dirty-session flushes, cap-release flushing, unlink dropping, and `ceph_encode_inode_release()` / `ceph_encode_dentry_release()` for outgoing MDS requests.

## Dependencies

- Depends on MDS session/client state, messenger messages, Ceph decode helpers, cap protocol structures, session locks, snap realms, inode metadata helpers, xattr/security helpers, inline data helpers, fscache invalidation, and fscrypt metadata fields.
- Uses Linux locking and lifecycle primitives: spinlocks, mutexes, rwsems, wait queues, completions, rbtree/list APIs, inode writeback, file locks, jiffies, kmem caches, and refcounted inodes/sessions.
- Integrates with `addr.c` through cap refs for buffered I/O, write-buffer refs, dirty cap marking, writeback queueing, and cache invalidation.

## Integration Points

- MDS protocol integration is through `CEPH_MSG_CLIENT_CAPS` messages and handlers for `CEPH_CAP_OP_GRANT`, `REVOKE`, `FLUSH`, `FLUSH_ACK`, `FLUSHSNAP`, `FLUSHSNAP_ACK`, `TRUNC`, `EXPORT`, and `IMPORT`.
- VFS integration occurs through fsync, inode writeback, file open-mode accounting, unlink cap dropping, xattr/security invalidation, file size/time/version updates, and dentry release encoding.
- Snapshot integration occurs through cap snaps, snap realm changes, snap flush work queues, and head snap context lifetime.
- Fscrypt integration appears in cap message version 12 fields and encrypted file-size reporting.
- Fscache/page-cache integration appears in nonblocking invalidation when cache/lazy caps are revoked.

## Risks

- Lock ordering is high risk: paths mix `i_ceph_lock`, session mutexes, MDS-client mutexes, cap dirty locks, cap delay locks, snap rwsem, dentry locks, and session cap locks.
- Cap state transitions must preserve `issued`, `implemented`, `wanted`, `dirty`, `flushing`, and revoking semantics. Losing a revocation ack or over-dropping implemented bits can break MDS/client coherence.
- Flush tid ordering matters. Both global and per-inode flush lists propagate wake flags to older entries so waiters are not lost.
- Snapshot handling is delicate: cap-snap dirty pages, sync writes, metadata snapshots, and flushsnap ordering must line up with address-space writeback.
- Import/export races are explicitly handled by sequence/migrate-sequence comparisons; regressions can strand auth caps or flushing items on the wrong session.
- Fscrypt size and auth metadata must not be changed unexpectedly on live inodes; the code warns on unexpected auth changes.
- Error paths for missing inodes, corrupt messages, blocklisted/shutdown clients, and forced cap purges must release refs and may need cap-release messages to unblock the MDS.

## Test/Build Signals

- Build with and without `CONFIG_FS_ENCRYPTION` and with Ceph debug/trace configs to cover message-size and parse variants.
- Runtime coverage should include open/read/write caps, delayed cap release, revoke under dirty writeback, fsync metadata flush, cap flush ack ordering, snapshot creation with dirty data, cap import/export during MDS migration, stale session renewal, unlink release, encrypted file metadata, inline data grants, and forced unmount/purge.
- Watch for lockdep reports, cap count invariant `BUG_ON`s, waiters stuck on `i_cap_wq` or `cap_flushing_wq`, dirty/flushing list leaks, and MDS/client cap mismatch warnings.
