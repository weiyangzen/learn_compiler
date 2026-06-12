# Research: sources/linux/drivers/md/dm-raid1.c

## Purpose
`dm-raid1.c` implements the legacy device-mapper `mirror` target. It mirrors writes to multiple devices, selects readable mirrors, tracks dirty/sync state with a dirty log and region hash, performs recovery with kcopyd, handles mirror/log failures, and exposes target lifecycle/status hooks.

## Important APIs/Data Structures
- `struct mirror_set` is the target context with mirror devices, bio queues, region hash, dm-io client, kcopyd client, recovery/status flags, workqueue, timer, and feature flags.
- `struct mirror` holds a `dm_dev`, offset, error count/type, and back pointer to the set.
- `struct dm_raid1_bio_record` stores retry state for direct reads and write-region state for end-io pending-count decrements.
- `mirror_ctr()` parses log, mirror devices, optional features, and creates work/recovery clients.
- `mirror_map()` handles direct reads when safe and queues writes or out-of-sync reads to the worker.
- `mirror_end_io()` decrements write region counts and retries failed direct reads.
- `do_mirror()` is the worker loop for region-state updates, recovery, queued reads/writes, and failures.

## Control Flow
Construction creates a dirty log, validates mirror count/device pairs, allocates the mirror set and region hash, sets max I/O length to region size, starts a `kmirrord` workqueue, parses `handle_errors`/`keep_log`, creates a kcopyd client, and wakes recovery work. The worker drains local read/write/failure queues, updates region hash states, starts recovery for quiesced regions, dispatches reads, classifies writes by region state, and processes failures.

Reads are direct-remapped if the dirty log says the region is in sync and a mirror is available. Otherwise they are queued for async dm-io read. Failed reads mark the mirror and retry on another in-sync mirror when possible. Writes are classified as sync, nosync, or recovering. Sync writes increment region pending counts and use dm-io to write every mirror. Recovering writes are delayed in the region hash. Nosync writes go only to the default mirror unless error-handling policy requires holding/failing them.

Recovery asks the region hash for no-sync regions, waits for pending writes to quiesce, copies data from the default mirror to other mirrors with kcopyd, and marks recovery success/failure back into the region hash.

## Dependencies
The file depends on DM bio-record helpers, dm-io, dm-kcopyd, dm-dirty-log, dm-region-hash, Linux workqueues/timers/mempools, and core device-mapper target APIs.

## Integration Points
It registers the `mirror` target. `dm-region-hash.c` supplies region state, delayed bio lists, and recovery gating. Dirty log implementations supply persistent sync state. `dm_io()` handles multi-device read/write/flush submission, while kcopyd handles resynchronization copying.

## Risks
Failure policy is subtle: without `handle_errors`, some failed writes may be completed as if successful; with `keep_log`, log failures can force I/O errors. The code stores a mirror pointer in `bio->bi_next` for internal async operations, so those bios must not be submitted to lower layers in that state. Suspend must stop recovery and drain worker queues in the right order to avoid delayed bio loss or deadlock. Region hash pending counts must be decremented exactly once per write.

## Test/Build Signals
Signals include successful `mirror` target build/registration, table parsing for core/disk logs, mirrored read/write I/O, read retry after injected leg failure, write failure handling under each feature combination, recovery after loading an out-of-sync log, suspend/resume with held bios, and status chars `A/F/D/S/R/U` matching injected failures.
