# Research: sources/linux/fs/gfs2/quota.c

## Purpose
`quota.c` implements clustered GFS2 quota accounting and enforcement. It caches per-user/per-group quota records in glock-protected `gfs2_quota_data` objects, accumulates local per-node quota changes in `quota_change<N>` files, periodically syncs those changes to the shared quota file, exposes VFS quotactl operations, and runs the `gfs2_quotad` background thread.

## Important APIs/Data Structures
- `gfs2_qd_lru`, `qd_hash_table`, `gfs2_qd_shrinker`: global quota-data cache, lookup table, LRU, and shrinker.
- `struct gfs2_quota_data`: per-ID quota state including qid, glock, lockref, LVB quota block cache, local change amount, quota-change slot, and buffer pointer.
- `struct gfs2_qadata`: per-inode quota allocation context referenced by `ip->i_qadata`.
- `gfs2_qa_get`/`gfs2_qa_put`: allocate/free per-inode quota allocation state.
- `gfs2_quota_hold`/`gfs2_quota_unhold`: collect quota-data objects and local quota-change buffers for an inode operation.
- `gfs2_quota_lock`/`gfs2_quota_unlock`: acquire quota glocks in sorted order and optionally sync near-limit changes on unlock.
- `gfs2_quota_check` and `gfs2_quota_change`: enforce limits and record local changes.
- `gfs2_quota_sync`, `gfs2_quota_refresh`, `gfs2_quota_init`, `gfs2_quota_cleanup`: sync, refresh, startup scan, and cleanup APIs.
- `gfs2_quotactl_ops`: VFS quota operations for state, get, set, and sync.

## Control Flow
Quota object lookup begins with `qd_get`, which searches the hash table under RCU and lockref protection, or allocates a new object and quota glock. `qdsb_get` combines `qd_get`, a local slot reservation in `sd_quota_bitmap`, and a buffer mapping in the local quota-change file. `gfs2_quota_hold` attaches all relevant uid/gid quota records to the inode's `i_qadata`, including old and new IDs for ownership changes.

An allocating operation calls `gfs2_quota_lock`, which sorts qds by qid and takes each quota glock through `do_glock`. `do_glock` reads the quota LVB in shared mode or refreshes it from the quota file under exclusive mode when forced or invalid. `gfs2_quota_check` compares current quota value plus local unsynced change against hard and warning limits. `gfs2_quota_change` calls `do_qc`, which updates the local quota-change record inside the per-node file and adjusts in-memory `qd_change`.

Sync is handled by `gfs2_quota_sync` and `do_sync`. Objects with pending changes are grabbed with `qd_grab_sync`, locked in sorted order, quota file space is reserved, a transaction adjusts shared quota records via `gfs2_adjust_quota`, and local quota-change entries are reduced by the synced amount. `gfs2_quotad` periodically calls quota sync and statfs sync according to tunables, also waking for forced statfs sync.

Startup `gfs2_quota_init` scans the local quota-change file, reconstructs in-memory quota-data objects for nonzero changes, detects duplicate identifiers, and builds the slot bitmap. Cleanup marks zero-ref objects dead, disposes them through the LRU path, waits for `sd_quota_count` to drop, and frees the bitmap.

## Dependencies
This file uses Linux quota, dqblk_xfs, list_lru, shrinker, RCU hlist, lockref, jhash, vmalloc, kthread/freezer, and buffer/page-cache APIs. It depends on GFS2 bmap, glock/glops, log, metadata I/O, resource group allocation, super/statfs, transaction, inode, and utility helpers.

## Integration Points
- `main.c` initializes quota hash buckets, LRU, caches, and shrinker.
- `ops_fstype.c` installs `gfs2_quotactl_ops`, loads `sd_quota_inode` and `sd_qc_inode`, and starts `gfs2_quotad`.
- Transaction paths call quota hold/check/change/unlock around block allocation.
- `log.c` and transaction helpers are used when quota sync writes quota and quota-change files.
- Statfs sync shares the `gfs2_quotad` wait loop through `gfs2_wake_up_statfs`.

## Risks
- Lock ordering is explicit: `qd_lock -> bucket lock -> qd lockref lock -> lru lock`, with `sd_bitmap_lock` also listed. Violating this can deadlock.
- Quota enforcement is intentionally fuzzy across nodes; sync frequency tunables affect maximum overrun.
- Local quota-change slots must stay in sync with `qd_slot_ref`, bitmap bits, and `QDF_CHANGE`; leaks or double clears can corrupt the per-node quota-change file.
- `do_sync` writes shared quota records under multiple glocks and filesystem transactions; allocation or journal failures can leave changes pending for retry.
- Startup duplicate quota-change records are treated as corruption and zeroed in-place.

## Test/Build Signals
- Build should include VFS quotactl operation signatures and Linux quota APIs.
- Runtime tests should cover quota off/account/on/quiet, user and group quotas, ownership changes, near-hard-limit allocation, warning throttling, quota sync, and quotactl get/set.
- Mount-time `gfs2_quota_init` may log `found N quota changes`.
- `gfs2_quotad` errors set `sd_log_error` and wake logd unless withdrawn or read-only.
