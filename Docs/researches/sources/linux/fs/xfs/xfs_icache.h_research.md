# Research: sources/linux/fs/xfs/xfs_icache.h

## Purpose
`xfs_icache.h` declares the public inode-cache, inode reclaim, block garbage-collection, and deferred inode-inactivation APIs used across XFS.

## Important APIs/Data Structures
- `struct xfs_icwalk` describes filtered inode-cache scans with owner ids, project id, minimum file size, scan limit, and flags.
- Public scan flags include sync mode and uid/gid/project/min-size filters; `XFS_ICWALK_FLAGS_VALID` describes the accepted user-visible mask.
- `XFS_IGET_*` flags control inode lookup creation, untrusted lookups, dontcache state, incore-only lookup, and no-retry behavior.
- Exported functions cover inode allocation/free, lookup, reclaim workers/counts/scans, blockgc tag management and scans, inodegc worker/start/stop/flush/push, and shrinker registration.

## Control Flow
- Callers use `xfs_iget` to obtain in-core inodes by number with optional locking.
- VFS eviction uses `xfs_inode_mark_reclaimable`, which ultimately drives inodegc or reclaim.
- Space-pressure and quota paths use blockgc functions to free speculative EOF/COW reservations.
- Mount lifecycle code starts/stops blockgc and inodegc and registers the inodegc shrinker.

## Dependencies
- Forward declarations require `struct xfs_mount`, `struct xfs_perag`, `struct xfs_dquot`, and `struct xfs_inode` from surrounding headers.
- `kuid_t`, `kgid_t`, `prid_t`, and integer types come from kernel/XFS platform headers.
- Implementations depend on workqueue callbacks for `struct work_struct`.

## Integration Points
- `xfs_inode.c` uses lookup, allocation, release, inodegc, and blockgc functions for namespace operations and inactivation.
- Quota paths call `xfs_blockgc_free_dquots` and `xfs_blockgc_free_quota`.
- Mount and shrinker code depend on the start/stop/register prototypes.

## Risks
- `XFS_IGET_CREATE` changes free-state validation semantics; passing it incorrectly can treat allocated inodes as corruption or free inodes as valid.
- `XFS_IGET_UNTRUSTED` is for cautious recovery paths and should not bypass validation accidentally.
- Synchronous blockgc scans can take IO/MMAP locks, so callers must respect the documented lock constraints.
- Header flag additions must remain disjoint from private implementation flags in `xfs_icache.c`.

## Test/Build Signals
- Public flag masks should be validated by ioctl or scan callers.
- Build failures usually indicate mismatched prototypes between this header and `xfs_icache.c`.
- Runtime tests should cover worker callbacks, shrinker registration, incore-only lookup, and blockgc filtering by owner/project/min-size.
