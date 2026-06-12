# Research: sources/linux/fs/afs/callback.c

## Purpose
Handles AFS callback invalidation: breaking file or volume callback promises, invalidating mmap mappings, and responding to server callback-reset requests.

## Important APIs/data structures
- `afs_invalidate_mmap_work()` unmaps page-table entries for mmap'd files after callbacks break.
- `afs_init_callback_state()` resets all callback promises for volumes served by a server.
- `afs_break_callback()` and `__afs_break_callback()` clear a vnode callback promise and notify lock/mmap subsystems.
- `afs_break_callbacks()` processes batches of `struct afs_callback_break`.
- `afs_lookup_volume_rcu()` finds volume records by id under RCU/seqlock protection.

## Control flow
Callback reset walks server volume entries and clears per-server and volume callback expiry, queueing mmap invalidation where needed. A file callback break clears new-content state, clears permits, increments callback-break counters if a promise existed, wakes lock waiters, and queues mmap invalidation for mapped regular files. Batch processing groups callback breaks by volume; vnode-zero/unique-zero breaks are treated as volume callbacks, while specific FIDs attempt inode lookup and break the matching vnode.

## Dependencies
Depends on AFS vnode/volume/server structures from `internal.h`, workqueues, RCU, seqlocks, inode lookup helpers, callback promise helpers, and tracing.

## Integration points
`cmservice.c` unmarshals server CB.CallBack/YFS callback RPCs and calls `afs_break_callbacks()`. File validation, locking, mmap, and permit logic elsewhere observe the callback break state.

## Risks
RCU lookup must handle concurrent volume tree changes and failed ref acquisition. `afs_break_some_callbacks()` assumes a volume pointer for volume-wide breaks; malformed callbacks or missing volume records require careful null handling. mmap invalidation is deferred work and must not race with vnode teardown.

## Test/build signals
Tests should simulate single-file callback breaks, volume-wide breaks, callback init-state reset, callbacks for unknown inodes/volumes, mmap invalidation, and lock-wait wakeups.
