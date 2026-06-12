# Research: sources/linux/fs/xfs/scrub/reap.c

## Purpose
This file disposes of old metadata blocks after online repair has built replacement structures. It reaps AG metadata extents, filesystem block bitmaps, inode forks, metadata-directory blocks, and realtime CoW blocks while respecting reverse mappings and crosslinks.

## Important APIs/Data Structures
Public APIs include `xrep_reap_agblocks`, `xrep_reap_fsblocks`, `xrep_reap_ifork`, `xrep_reap_metadir_fsblocks`, `xrep_reap_rtblocks` under realtime support, `xrep_bufscan_max_sectors`, and `xrep_bufscan_advance`. `struct xreap_state` tracks scrub context, owner information or inode/fork target, buffer invalidation counts, and deferred intent limits. `struct xrep_bufscan` is declared in `reap.h`.

## Control Flow
For AG and fsblock bitmaps, reaping walks extents, uses rmap btrees to split each extent into crosslinked and non-crosslinked runs, invalidates buffers for owned blocks, and either removes only reverse mappings for crosslinked blocks or frees blocks through deferred frees. CoW staging uses refcount removal paths. AGFL blocks are returned one at a time. For file forks, it reads bmap extents, checks per-block rmap ownership with inode owner info, invalidates plausible buffers, schedules bmap/rmap removal, adjusts quota block counts, and frees non-crosslinked blocks. Realtime CoW reaping uses rtgroup locks and realtime rmap/refcount/free flags.

## Dependencies
The file depends on rmapbt, refcountbt, allocation/free intents, bmap intents, quota accounting, buffer cache invalidation, AG/rtgroup locking, bitmap walkers, repair transaction rolling, and deferred-op limits.

## Integration Points
Repair code calls these helpers after replacing btrees or attr/data forks so old blocks do not remain leaked or crosslinked. Metadata-directory repairs call `xrep_reap_metadir_fsblocks` and then reset metafile reservations.

## Risks
Crosslinked metadata can only be partly repaired: the code removes this owner mapping but leaves other owners for later rebuilds. Buffer cache aliasing is difficult, so it scans plausible buffer sizes but cannot catch every overlap. Log reservation sizing controls how many invalidations and deferred intents can be queued before rolling or finishing.

## Test/Build Signals
Runtime signals include tracepoints for selection, disposal, buffer invalidation, and limit calculation. Assertions require rmapbt for all reaping paths. Realtime support is conditional on `CONFIG_XFS_RT`; otherwise `xrep_reap_rtblocks` returns `-EOPNOTSUPP`.
