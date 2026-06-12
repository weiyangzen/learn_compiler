# Research: sources/linux/fs/gfs2/quota.h

## Purpose
`quota.h` declares GFS2 quota allocation, locking, checking, changing, syncing, initialization, cleanup, background-thread, and quotactl interfaces. It also provides an inline helper that combines quota locking and checking for allocation paths.

## Important APIs/Data Structures
- `NO_UID_QUOTA_CHANGE` and `NO_GID_QUOTA_CHANGE`: sentinels for operations that do not change ownership IDs.
- `gfs2_qa_get`/`gfs2_qa_put`: per-inode quota allocation data lifetime.
- `gfs2_quota_hold`/`gfs2_quota_unhold`: hold quota-data records for inode operations.
- `gfs2_quota_lock`/`gfs2_quota_unlock`: lock/unlock quota records around allocation.
- `gfs2_quota_check`: compute allowed allocation against quota limits.
- `gfs2_quota_change`: record usage deltas in local quota-change state.
- `gfs2_quota_sync`, `gfs2_quota_refresh`, `gfs2_quota_init`, `gfs2_quota_cleanup`, `gfs2_quotad`: subsystem management APIs.
- `gfs2_quota_lock_check`: inline helper that bypasses checks for quota-off or privileged callers, locks otherwise, and performs enforcement unless quota mode is account-only.
- `gfs2_quotactl_ops`, `gfs2_qd_lru`, `gfs2_qd_shrinker_init`, `gfs2_qd_shrinker_exit`, `gfs2_quota_hash_init`: global integration points.

## Control Flow
Allocation code can call `gfs2_quota_lock_check`, which initializes `ap->allowed`, skips enforcement when appropriate, takes quota locks, and calls `gfs2_quota_check` unless the mount is in accounting-only mode. On failure after locking, it unlocks before returning.

## Dependencies
The header depends on Linux list LRU and GFS2 inode/superblock forward declarations. The inline helper relies on capability checks, mount quota modes, `struct gfs2_alloc_parms`, and `GFS2_SB`.

## Integration Points
- Included by module init, mount, inode/allocation, and quota implementation paths.
- `gfs2_quotactl_ops` is installed into `super_block::s_qcop` during mount.
- `gfs2_quotad` is started by the mount thread setup code.

## Risks
- Callers using lower-level quota APIs must pair hold/unhold and lock/unlock correctly; the inline helper handles only the common allocation check.
- `gfs2_quota_lock_check` leaves quotas locked on success, so callers must later call `gfs2_quota_unlock`.
- Privileged callers and quota-off mounts skip enforcement but may still need accounting behavior elsewhere.

## Test/Build Signals
- Allocation tests should verify `ap->allowed` updates and unlock-on-error behavior.
- Build failures here typically indicate changed allocation parameter or quotactl APIs.
- Quota mode tests should cover off, account, on, and quiet semantics through this interface.
