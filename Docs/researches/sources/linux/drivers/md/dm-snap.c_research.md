# Research: sources/linux/drivers/md/dm-snap.c

## Purpose
`dm-snap.c` implements the device-mapper snapshot, snapshot-origin, and snapshot-merge targets. It tracks origin-to-COW exceptions, intercepts origin writes to preserve old data, maps snapshot reads/writes to origin or COW devices, supports snapshot metadata handover across table reloads, and merges persistent snapshot data back into the origin.

## Important APIs/Data Structures
- `struct dm_snapshot` is the central context: origin/COW devices, target pointer, validity/overflow/active flags, pending and complete exception tables, pending exception mempool, tracked read chunks, exception store, kcopyd client, merge state, and queued merge-overlap bios.
- `struct dm_snap_pending_exception` represents an in-flight COW copy. It embeds `struct dm_exception`, queues origin and snapshot bios waiting for completion, stores copy state and sequence numbers, and supports full-chunk write bypass.
- `struct dm_exception_table` is a hash table of exceptions, optionally grouping consecutive chunks via `hash_shift`.
- `struct origin` maps an origin block device to all snapshots using it; `struct dm_origin` is the private context for the `snapshot-origin` target.
- Registered target types are `"snapshot"`, `"snapshot-origin"`, and `"snapshot-merge"`.

## Control Flow
Module initialization sets up exception stores, origin hash tables, slab caches, and registers all three targets. `snapshot_ctr()` parses origin, COW, store type, chunk size, and optional discard features, opens devices, creates an exception store, initializes hash tables, kcopyd, pending mempool, and tracked-chunk state, then registers the snapshot against its origin. If this is a handover destination, metadata load is skipped until resume; otherwise the exception store loads metadata through `dm_add_exception()`.

Snapshot mapping first handles flushes, invalid snapshots, throttling, and per-chunk locks. Reads without an exception go to origin and are tracked so copy/merge cannot overwrite a chunk under read. Reads or writes with a completed exception are remapped to COW. Snapshot writes with no exception allocate or find a pending exception, remap the bio to the new COW chunk, queue the bio, and start either a kcopyd origin-to-COW copy or a full-bio write bypass when the write covers the whole chunk. `pending_complete()` commits metadata, moves the exception to the complete table, waits for conflicting reads, releases queued bios, and retries origin writes.

Origin writes enter through `origin_map()` and `do_origin()`. `__origin_write()` scans all active non-merging snapshots for the origin, creates pending exceptions for chunks not yet copied, queues the origin bio behind the relevant exception, and starts kcopyd work. If no exception is needed, the origin bio is remapped directly.

Snapshot merge uses the exception store `prepare_merge()`/`commit_merge()` callbacks to copy consecutive COW chunks back to origin. It first triggers any needed exceptions in other snapshots, waits for pending exceptions, marks the merging range, waits for conflicting tracked I/O, performs kcopyd copy to origin, flushes, commits metadata removal, removes in-memory exceptions, releases queued bios, and repeats until no exceptions remain or a failure stops the merge.

Resume/presuspend paths manage handover and merge lifecycle. `snapshot_resume()` can suspend the origin mapped device, swap exception tables and stores between old and new snapshot instances sharing a COW, reregister by chunk size, and activate the snapshot. `snapshot_merge_resume()` then starts merge and sets max I/O length to the minimum origin snapshot chunk size.

## Dependencies
This file depends on the DM target API, `dm-exception-store.h`, `dm-kcopyd`, mempools, rbtrees, hlist tables, block bio submission, flushes, and mapped-device suspend/resume helpers. It also depends on persistent and transient store modules being registered through the exception-store layer.

## Integration Points
- Exception stores call back into `dm_add_exception()` during metadata load and into `pending_complete()` after metadata commits.
- `dm-table.c` invokes target constructors, destructors, status, iterate-devices, I/O hints, and suspend/resume callbacks.
- Origin hash tables connect independent `snapshot` and `snapshot-origin` targets sharing the same block device.
- `dm-table_event()` notifies userspace when snapshots invalidate or stripe-like events occur.
- Discard hints and per-I/O data size feed queue-limit and bio-allocation setup.

## Risks
- Concurrency is complex: `_origins_lock`, per-snapshot rwsem, per-exception hash slot locks, tracked-chunk locks, sequence ordering, and mempool lifetime all interact.
- Exception handover requires the source snapshot to be suspended; failures invalidate the destination or prevent resume.
- Merge correctness depends on reverse removal of consecutive exception ranges and waiting for overlapping I/O.
- Snapshot COW exhaustion can either invalidate the snapshot or enter overflow mode depending on store/userspace support.
- Full-chunk write bypass changes callback wiring for the original bio and must restore end I/O before completion.
- The origin write path must split writes at the minimum snapshot chunk boundary to avoid missing exceptions.

## Test/Build Signals
- Build should register all three target aliases and exception-store support.
- Snapshot smoke tests should cover read-before-write, origin write COW, snapshot write COW, full-chunk snapshot write, flush and discard behavior.
- Persistent reload should rebuild exception tables, while transient reload should not.
- Merge tests should validate I/O queuing over merging chunks, merge completion, failure reporting, and metadata removal.
- Suspend/resume tests should exercise exception handover between tables sharing the same COW.
