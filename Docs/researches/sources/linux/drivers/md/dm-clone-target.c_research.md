# Research: sources/linux/drivers/md/dm-clone-target.c

## Purpose

This file implements the Device Mapper `clone` target. It presents a logical device backed initially by a source device and gradually hydrates regions onto a destination device. Reads for unhydrated regions come from the source, hydrated regions use the destination, writes to unhydrated regions trigger immediate hydration, and background work eventually copies all regions to the destination.

## Important APIs/Data Structures

- `struct clone` is the target state: metadata/destination/source devices, region geometry, metadata handle, hydration hash table, in-flight counters, mempool, deferred bio lists, workqueue, kcopyd client, commit lock, hydration thresholds, saved constructor args, mode, and feature flags.
- `enum clone_metadata_mode` tracks write, read-only, and fail states for metadata behavior.
- `struct dm_clone_region_hydration` tracks one active region hydration, including the region number, deferred bios waiting on it, optional overwrite bio, callback state, status, and hlist/list links for hash lookup and batching.
- `struct hash_table_bucket` guards active hydrations by region so concurrent writers to the same unhydrated region share one hydration and queue behind it.
- Feature bits include discard passdown, background hydration enabled, and hydration suspended.
- The DM target hooks are registered through `clone_target`: constructor/destructor, map/endio, postsuspend/resume, status, message, I/O hints, and device iteration.

## Control Flow

- Module init creates the hydration slab cache and registers the `clone` target. `clone_ctr()` parses metadata, destination, source, region size, feature args, and core args; opens clone metadata; initializes the hydration hash table, deferred lists, workqueue, kcopyd client, mempool, commit lock, and DM flush/discard support.
- `clone_map()` increments the in-flight I/O count, fails I/O in fail mode, sends preflush bios to the destination after arranging metadata commit behavior, handles discards by fast-hydrating discarded regions, and offsets normal bios into target space.
- For normal bios, `clone_map()` sends hydrated regions to the destination, sends unhydrated reads to the source, and sends unhydrated writes to the destination only after starting or joining hydration for that region.
- `hydrate_bio_region()` serializes hydration per region through the hash table. It queues duplicate writes on the active hydration, starts a new hydration descriptor when needed, and handles races where another path hydrated the region first.
- Hydration is completed either by `dm_kcopyd_copy()` for source-to-destination copy or by an overwrite bio for full-region writes. Completion updates metadata with `dm_clone_set_region_hydrated()`, removes the hydration from the hash table, completes the overwrite bio, releases deferred bios, and wakes suspend waiters when the last hydration finishes.
- Background hydration scans for unhydrated regions from `hydration_offset`, batches adjacent regions up to the configured batch size, and honors hydration enabled, threshold, suspend, and in-flight I/O conditions.
- `commit_metadata()` checks whether the metadata changed, calls `dm_clone_metadata_pre_commit()`, flushes the destination device, then calls `dm_clone_metadata_commit()`. It is serialized by `commit_lock`.
- Worker flow processes deferred bios, deferred discards, deferred flush/FUA completions, metadata commits, and background hydration. A delayed waker periodically restarts commits and background hydration.
- `clone_postsuspend()` cancels periodic work, marks hydration suspended, waits for active hydrations to finish, flushes the workqueue, and commits metadata. `clone_resume()` clears suspension and wakes work.

## Dependencies

- Clone metadata APIs from `dm-clone-metadata.h` for hydration state, two-phase commit, abort, read-only/read-write transitions, reload, counters, and metadata sizing.
- Device Mapper core APIs for target registration, table events, target offsets, device lookup/release, status output, queue-limit stacking, and remap submission.
- Kernel block APIs for bios, flush/FUA/discard handling, queue limits, `blkdev_issue_flush`, and direct `submit_bio_noacct`.
- `dm_kcopyd` performs source-to-destination region copies. Slab cache and mempool allocation keep hydration descriptors available under I/O pressure.
- Workqueues, delayed work, spinlocks, mutexes, wait queues, atomics, hlist hash buckets, and memory barriers coordinate asynchronous hydration and suspend safety.

## Integration Points

- Userspace integrates through the `clone` target table, status output, and messages: `enable_hydration`, `disable_hydration`, `hydration_threshold`, and `hydration_batch_size`.
- Metadata integration is central: fast map decisions depend on the in-core hydrated bitmap, and durable state is advanced only by the metadata two-phase commit protocol.
- Destination-device flushes are part of metadata commit ordering. Flush/FUA bios are deferred until metadata changes are committed or until the existing destination flush can satisfy the request.
- Discard handling can skip source copying by marking destination regions hydrated and optionally passing discard to the destination device if queue limits support it.
- Queue-limit integration exposes region-sized `io_min`/`io_opt` hints and discard limits that reflect destination discard capability.
- Table events notify userspace on metadata mode changes and when hydration becomes complete.

## Risks

- Crash consistency depends on strict ordering: region data must be written and the destination must be flushed after metadata pre-commit but before metadata commit.
- Active hydration hash locking prevents duplicate region copies; mistakes in bucket insertion/removal or deferred-bio handling can lose or double-submit bios.
- `ios_in_flight` throttles background hydration around foreground I/O. Incorrect increments/decrements or wakeups can stall hydration or interfere with suspend.
- Metadata errors trigger abort, read-only mode, and in-core bitset reload. Continuing to hydrate after read-only transition would fail metadata updates and cause I/O errors.
- Discards are treated as fast hydration. Incorrect range calculation or passdown behavior can mark data as destination-owned when it has not been safely handled.
- Suspend relies on setting `DM_CLONE_HYDRATION_SUSPENDED`, a memory barrier, waiting for `hydrations_in_flight`, and flushing the workqueue. Reordering this path risks committing while copies are still active.

## Test/Build Signals

- Build signal: compilation must resolve `dm_clone_*` metadata APIs, kcopyd, target registration, and block-layer flush/discard helpers; module init must register `clone_target`.
- Constructor signal: valid table lines should parse three devices and a power-of-two region size within allowed bounds, reject mismatched device sizes, open metadata, and warn on oversized metadata devices.
- Status signal: `dmsetup status` should show metadata usage, region size, hydrated count, total regions, in-flight hydrations, feature flags, core args, and metadata mode.
- Runtime signal: reads from unhydrated regions should map to source; reads/writes after hydration should map to destination; writes to unhydrated regions should defer until hydration completes.
- Commit signal: flush/FUA requests, periodic commits, and suspend should persist hydrated regions so reopening the target sees the same bitmap.
- Control signal: messages should pause/resume background hydration and adjust threshold or batch size without corrupting active foreground hydration.
