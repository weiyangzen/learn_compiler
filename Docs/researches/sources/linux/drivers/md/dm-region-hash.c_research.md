# Research: sources/linux/drivers/md/dm-region-hash.c

## Purpose
`dm-region-hash.c` implements the shared dirty-region hash used by the DM mirror target to track per-region clean, dirty, nosync, and recovering states. It coordinates pending writes, delayed bios, dirty-log updates, recovery throttling, and state transitions between normal I/O and resynchronization.

## Important APIs/Data Structures
- `struct dm_region_hash` holds region geometry, dirty log, hash buckets, state lists, recovery semaphore/count, mempool, callbacks, and target context.
- `struct dm_region` stores region key, state, hash/list nodes, pending I/O count, and delayed bios.
- `dm_region_hash_create()`/`dm_region_hash_destroy()` allocate and free the hash, bucket table, mempool, and dirty log.
- `dm_rh_inc_pending()` and `dm_rh_dec()` bracket write I/O for affected regions.
- `dm_rh_mark_nosync()` records write/flush failures that make a region unsafe to mark clean.
- `dm_rh_recovery_prepare()`, `dm_rh_recovery_start()`, and `dm_rh_recovery_end()` drive recovery.
- `dm_rh_delay()` stores bios that must wait for recovery completion.

## Control Flow
Region lookup first checks the hash under `hash_lock`; missing regions are allocated from a mempool and initialized from the dirty log’s `in_sync()` result. Clean regions may be placed on `clean_regions` for later removal. Writes call `dm_rh_inc_pending()`, which turns clean regions dirty and marks them in the dirty log. Completion calls `dm_rh_dec()`, which moves zero-pending dirty regions back to the clean list, zero-pending recovering regions to `quiesced_regions`, or keeps nosync regions resident.

`dm_rh_update_states()` splices clean/recovered/failed-recovered lists out under locks, removes their hash entries, clears or updates dirty-log state, dispatches delayed bios, releases recovery slots, and flushes the log. Recovery preparation consumes semaphore slots, asks the dirty log for resync work, marks regions recovering, and either waits for pending writes or moves them to `quiesced_regions`. Recovery start hands a quiesced region to the caller; recovery end queues it for success/failure processing.

## Dependencies
The file depends on `linux/dm-dirty-log.h`, `linux/dm-region-hash.h`, Linux lists, rwlocks, spinlocks, semaphores, mempools, vmalloc, and callbacks supplied by the owning target for bio dispatch and worker wakeups.

## Integration Points
`dm-raid1.c` creates this hash and provides callbacks to queue delayed writes, wake `kmirrord`, and wake recovery waiters. Dirty log implementations provide persistent region state through `mark_region`, `clear_region`, `set_region_sync`, `get_resync_work`, `get_sync_count`, and `flush`.

## Risks
The file uses two locks with distinct domains: `hash_lock` for bucket membership and `region_lock` for state lists, delayed bios, and region state. Lock-order changes can deadlock or race list removal. Flush failures permanently prevent marking regions clean until handled. `dm_rh_delay()` appends bios while holding only the hash read lock, relying on the region’s lifetime while present in the hash. Recovery slot accounting must balance semaphore and `recovery_in_flight` updates or suspend can hang.

## Test/Build Signals
Signals include successful module build and exported symbol resolution for the mirror target. Functional tests should cover writes moving clean-to-dirty-to-clean, write failure to nosync, delayed writes during recovery, successful and failed recovery completion, flush failure behavior, suspend waiting for recovery-in-flight to drain, and dirty-log flush/update calls.
