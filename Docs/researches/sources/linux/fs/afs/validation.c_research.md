# Research: sources/linux/fs/afs/validation.c

## Purpose
`validation.c` verifies vnode and volume freshness using AFS callback promises, VolSync timestamps, RO snapshot counters, and cache scrub counters. It decides when to fetch status, update volume callback state, invalidate pagecache, and mark deleted vnodes stale.

## Important APIs/Data Structures
- `afs_check_validity()` quickly determines whether a vnode appears current.
- `afs_update_volume_state()` processes callback promises and VolSync state after successful operations.
- `afs_validate()` performs blocking validation and cache invalidation when needed.
- Internal helpers handle server exclusion, volume creation/update timestamp changes, and data zapping.
- Key fields include `volume->cb_v_break`, `cb_v_check`, `cb_ro_snapshot`, `cb_scrub`, `cb_expires_at`, and vnode mirrors of those counters.

## Control Flow
Fast validity checks reject deleted vnodes as valid-but-stale, then compare volume break/check counters, vnode and volume callback expiry, RO snapshot counters, scrub counters, and `AFS_VNODE_ZAP_DATA`. Blocking validation takes `validate_lock`, optionally serializes volume-wide checking with `cb_check_lock`, unmaps pages if snapshot/scrub counters changed, fetches status if callbacks expired or counters changed, updates vnode mirrors, and invalidates file data or symlink content if required. Volume-state update processes VolSync creation/update changes under `volsync_lock`, detects RO release versus regression, records volume callback expiry, and advances `cb_v_check`.

## Dependencies
The file depends on callback handling, status-fetch RPCs, volume status refresh, server lists/exclusion flags, inode/pagecache invalidation, symlink invalidation, tracepoints, and AFS operation state.

## Integration Points
`security.c` calls validation before permission checks. `symlink.c` validates before returning cached link text. File, directory, and inode operations call `afs_validate()` before trusting cached data. `rotate.c` calls `afs_update_volume_state()` after successful RPC replies.

## Risks
This is a cache-coherency-critical file. Mishandling RO release, volume timestamp regression, callback expiry thresholds, or server exclusion can expose stale data or unnecessarily scrub caches. Lock ordering between vnode `validate_lock` and volume `cb_check_lock` must stay consistent. Fetch-status failures for missing files set `AFS_VNODE_DELETED` and translate to `-ESTALE`.

## Test/Build Signals
Runtime tests should cover callback expiry, CB.InitCallBackState effects, vnode callback breaks, RO `vos release` advancement, VolSync timestamp regression, deleted vnode validation, mmap unmapping on snapshot change, regular-file pagecache invalidation, and symlink invalidation. Trace events from invalidation and callback-break paths are primary diagnostics.
