# Research: sources/linux/fs/ceph/quota.c

## Purpose

`quota.c` implements CephFS quota tracking and enforcement helpers. It handles quota update messages from the MDS, tracks whether any quota realms exist, looks up hidden quota realm inodes outside the visible mount root, walks snap realm ancestry to find quota limits, checks max-files and max-bytes limits before operations, detects quota-approaching writes, and adjusts `statfs` output when the mounted root is quota-limited.

## Important APIs/Data Structures

- `ceph_adjust_quota_realms_count()` increments or decrements `mdsc->quotarealms_count` when inode quota state changes.
- `ceph_handle_quota()` processes `CEPH_MSG_CLIENT_QUOTA` and updates inode recursive byte/file/subdir counts plus max quota values.
- `struct ceph_quotarealm_inode` nodes cache hidden quota realm inodes or recent failed lookup timeouts in `mdsc->quotarealms_inodes`.
- `find_quotarealm_inode()` finds or creates a cached hidden-realm node in an rbtree.
- `lookup_quotarealm_inode()` performs cached lookup or getattr for realm inodes not visible from the mountpoint and rate-limits failed lookups with a timeout field.
- `ceph_cleanup_quotarealms_inodes()` frees the cached hidden-realm rbtree during unmount.
- `get_quota_realm()` walks snap realms and returns the first realm with a requested quota type, with retry behavior when it must drop `snap_rwsem` for inode lookup.
- `ceph_quota_is_same_realm()` compares the quota realm for two inodes.
- `check_quota_exceeded()` implements max-files, max-bytes, and max-bytes-approaching checks while walking realm ancestry.
- Public enforcement helpers are `ceph_quota_is_max_files_exceeded()`, `ceph_quota_is_max_bytes_exceeded()`, `ceph_quota_is_max_bytes_approaching()`, and `ceph_quota_update_statfs()`.

## Control Flow

Quota update messages enter through `ceph_handle_quota()`, dispatched by `mds_client.c`. The handler takes an MDS stopping blocker, validates message length, finds the inode by vino, updates recursive usage fields and quota max values under `i_ceph_lock`, drops the inode reference, and releases the blocker.

Before expensive quota walks, `ceph_has_realms_with_quotas()` checks the global `quotarealms_count`. If no quota realms are known and the mount root is the real CephFS root, it returns false. Reserved stray directories also return false. Subtree mounts may still have unknown ancestors with quotas, so they conservatively return true.

Hidden quota realm lookup is cached by inode number. `lookup_quotarealm_inode()` serializes per-node work with `qri->mutex`, reuses cached inodes with caps, refreshes cached inodes via `__ceph_do_getattr()`, or calls `ceph_lookup_inode()` for uncached hidden inodes. Failed lookups store a 60-second timeout to avoid repeated useless requests.

`get_quota_realm()` starts from an inode's snap realm and walks parent realms. For each realm it tries to obtain the associated inode from `realm->inode`; if missing, it temporarily drops `mdsc->snap_rwsem`, performs hidden realm lookup, reacquires the semaphore, and either returns `-EAGAIN` when non-retry atomic lookup was requested or restarts the walk. It returns the first realm with the requested quota kind, or the root realm if no parent remains.

`ceph_quota_is_same_realm()` needs an atomic comparison of two realm lookups under `snap_rwsem`. It allows the first lookup to retry internally but asks the second lookup not to retry; if the second had to drop the semaphore, it releases the first realm and restarts the whole comparison.

`check_quota_exceeded()` walks from the target inode's snap realm up to root. It obtains each realm inode, reads max and recursive usage under inode lock, applies the selected operation test, and stops when exceeded or at root. Max files uses `i_rfiles + i_rsubdirs + delta`; max bytes uses `i_rbytes + delta`; approaching returns true when the write delta consumes more than one sixteenth of remaining quota.

`ceph_quota_update_statfs()` finds the quota realm that applies to the mounted root for max bytes, computes block counts from max bytes and recursive bytes, handles small quotas by switching to 4 KiB fragment size, clamps over-quota free blocks to zero, and updates `f_blocks`, `f_bfree`, and `f_bavail` only when a max-bytes quota was found.

## Dependencies

The file depends on Linux `statfs`, inode reference counting, rbtree, mutexes, spinlocks, jiffies timeouts, and block-size constants. Ceph dependencies include `super.h`, `mds_client.h`, inode helpers, snap realm reference helpers, quota accessors such as `__ceph_has_quota()` and `__ceph_update_quota()`, hidden inode lookup/getattr helpers, MDS stopping blockers, and Ceph logging.

## Integration Points

- `mds_client.c` dispatches quota messages to `ceph_handle_quota()` and initializes/cleans `mdsc->quotarealms_inodes`.
- Inode quota state updates elsewhere call `ceph_adjust_quota_realms_count()`.
- VFS create/write paths call quota exceeded/approaching helpers before creating files or growing file size.
- `statfs` paths call `ceph_quota_update_statfs()` to present quota-limited capacity for subtree mounts or quota roots.
- Snap realm management provides `i_snap_realm`, parent realm links, realm inode pointers, and realm locking/refcounting.

## Risks

- `get_quota_realm()` and `check_quota_exceeded()` intentionally drop `snap_rwsem` to look up missing hidden realm inodes, then restart. Missing a restart or mishandling returned realm refs can race snap realm changes.
- Hidden realm inode caching stores both successful inode pointers and failed lookup timeouts. Stale cached failures can temporarily ignore a quota realm for up to 60 seconds.
- The quota fast path is conservative for subtree mounts: it may perform quota walks even when no quota applies because ancestors outside the mount root are unknown.
- Max-bytes arithmetic uses `rvalue + delta`; callers pass positive deltas after checking size growth. Overflow is unlikely for normal limits but should be considered around extreme values.
- `ceph_quota_is_same_realm()` compares realm pointers, so realm lifetime/ref correctness is essential.
- `statfs` small-quota handling mutates `buf->f_frsize` and reports minimum one block for very small quotas; off-by-one behavior here directly affects user-visible capacity.
- Message handling trusts `ceph_find_inode()` to find only cached inodes. Quota updates for uncached inodes are logged and dropped.

## Test/Build Signals

- Build coverage should include quota functions with MDS client and snap realm code.
- Runtime tests should cover MDS quota update messages, create denial at max-files, write denial at max-bytes, approaching detection near one-sixteenth remaining space, subtree mounts with quota ancestors, and hidden quota realm lookup failures/retries.
- `statfs` tests should cover normal quotas, over-quota state, quotas below 4 MiB, quotas below 4 KiB, and no-quota roots.
- Recovery/unmount tests should verify `ceph_cleanup_quotarealms_inodes()` releases cached hidden inodes and that quota checks tolerate transient `NULL i_snap_realm` after session rejection.
