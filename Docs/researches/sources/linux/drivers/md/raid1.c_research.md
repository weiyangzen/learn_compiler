# Research: sources/linux/drivers/md/raid1.c

## Purpose

`raid1.c` implements the Linux MD RAID1 mirroring personality. It handles normal reads and mirrored writes, write-behind for write-mostly devices, read balancing, bad-block repair, retry-thread processing, resync/check/repair, hot add/remove, resize/reshape, takeover from limited RAID5 configurations, queue-limit setup, and MD module registration.

## Important APIs/Data Structures

- `struct r1conf` is the per-array private state stored in `mddev->private`. It owns mirror slots, retry lists, pending write lists, barrier-bucket arrays, mempools, the resync buffer pool, split bioset, temporary repair page, and the RAID1 thread.
- `struct r1bio` tracks one logical RAID1 operation, including master bio, target cloned bios, sector range, selected read disk, remaining completions, write-behind accounting, and state flags.
- `struct raid1_info` stores each mirror's `md_rdev`, head position, and sequential-read tracking.
- `check_and_add_serial()`, `wait_for_serialization()`, and `remove_serial()` serialize overlapping write ranges using per-rdev interval trees when collision serialization is requested.
- `read_balance()` and its helpers choose a read mirror based on resync windows, bad blocks, write-mostly flags, pending depth, rotational status, head distance, and sequential access.
- `wait_barrier()`, `wait_read_barrier()`, `raise_barrier()`, `lower_barrier()`, `freeze_array()`, and `unfreeze_array()` coordinate normal I/O, sync I/O, error repair, and management operations.
- `raid1_make_request()` is the primary I/O entry point.
- `raid1d()` is the per-array worker thread for retries, failed writes, read-error repair, and sync-write continuation.
- `raid1_sync_request()` constructs resync/check/repair work.
- `raid1_personality` registers the MD callbacks.

## Control Flow

Startup enters `raid1_run()`. It validates level and reshape state, builds or reuses `r1conf` through `setup_conf()`, applies queue limits, computes degraded state, requires at least one active mirror, installs the RAID1 thread, sets failfast support, sets array size, and registers integrity metadata.

Normal reads enter `raid1_make_request()`, which handles pref flushes, aligns the request to the current barrier unit, and calls `raid1_read_request()`. Reads wait only for whole-array freeze, allocate or reuse an `r1bio`, select a mirror with `read_balance()`, optionally split around bad blocks or barrier limits, clone the bio to the chosen member, set failfast when safe, and submit it. `raid1_end_read_request()` completes successful reads or queues failed reads to `raid1d()` as `R1BIO_ReadError`.

Normal writes call `md_write_start()` and then `raid1_write_request()`. Writes wait for cluster resync exclusions, local barrier buckets, and blocked rdevs. The function records eligible mirrors, constrains the write around known bad blocks, optionally creates a write-behind copy for write-mostly devices, clones one bio per target mirror, optionally serializes overlapping writes, queues or submits lower writes through the shared plug helper, and completes once all required mirrors finish. `raid1_end_write_request()` marks successful mirrors, detects write errors, handles bad-block clearing, and controls early completion for write-behind.

The retry thread `raid1d()` drains `bio_end_io_list` only when superblock changes are not pending, flushes pending bitmap-ordered writes, and processes `retry_list` entries. It dispatches sync bios to `sync_request_write()` or `handle_sync_write_finished()`, normal write problems to `handle_write_finished()`, and read errors to `handle_read_error()`. Read repair freezes the array, synchronously reads another good mirror into `tmppage`, writes the data back, rereads for verification, records bad blocks when recovery is impossible, then retries the original read on another mirror.

Resync/check/repair enters `raid1_sync_request()`. It initializes the resync pool lazily, skips clean bitmap regions when allowed, raises the appropriate barrier bucket, allocates an `r1bio` with preallocated pages, chooses read and write targets, handles bad blocks present on all in-sync devices, sizes the request to the bitmap, barrier unit, and `resync_max`, updates clustered resync windows, and submits one or all read bios depending on whether this is normal recovery or user-requested check/repair. Completion flows through `end_sync_read()`, `sync_request_write()`, `end_sync_write()`, `process_checks()`, and `handle_sync_write_finished()`.

Management flows include `raid1_add_disk()`, `raid1_remove_disk()`, `raid1_spare_active()`, `raid1_resize()`, `raid1_reshape()`, `raid1_quiesce()`, and `raid1_takeover()`. Removal and reshape freeze the array when mirror-slot mutation could race with in-flight bios. Reshape only changes disk count; chunk size, layout, and level changes are rejected.

## Dependencies

This file depends heavily on MD core (`md.h`) for device lists, personalities, recovery bits, superblock flags, write accounting, integrity, flushes, thread management, reshape state, and bad-block helpers. It includes `raid1.h` for private structures and barrier constants, `raid1-10.c` for shared mirrored-RAID helpers, `md-bitmap.h` for write-intent bitmap and write-behind coordination, and `md-cluster.h` for clustered resync exclusion and window updates. It also uses block-layer bio cloning/splitting/submission, mempools, biosets, wait queues, spinlocks, RCU-style pointer publication, interval trees, kernel pages, tracepoints, and seq_file status output.

## Integration Points

- MD core calls `raid1_personality` callbacks for request handling, run/free, status, errors, hot add/remove, spare activation, sync, resize, reshape, quiesce, size, and takeover.
- Lower block devices receive cloned member bios via `submit_bio_noacct()`, synchronous repair I/O via `sync_page_io()`, and write probing via `submit_bio_wait()`.
- Bitmap operations order writes, track sync progress, implement write-behind limits, and close sync state when resync finishes.
- Cluster operations gate writes against remote resync areas and publish local resync windows.
- Sysfs is notified or relinked when devices become active, replacements are promoted, or reshape repacks mirror slots.
- Bad-block metadata and recovery flags connect read/write error handling to later repair or replacement.

## Risks

- Barrier-bucket accounting is concurrency-critical. `nr_pending`, `nr_waiting`, `nr_queued`, and `barrier` must remain balanced across normal I/O, retry queues, sync I/O, freeze, and nowait failure paths.
- `rdev` pointers in mirror slots can change under removal; safe access relies on documented locking, pending-reference, or resync-context rules from `raid1.h`.
- Write-behind completes the master bio before write-mostly targets finish, so bitmap accounting, collision serialization, and behind counters must stay correct.
- Read repair freezes the array and performs synchronous I/O; failure paths must avoid leaking rdev pending counts or leaving barriers raised.
- Bad-block aware splitting is subtle, especially with atomic writes where partial mirror writes are intentionally rejected.
- Textual inclusion of `raid1-10.c` makes shared helper assumptions part of this compilation unit.

## Test/Build Signals

- Build coverage should compile RAID1 with current block, bitmap, cluster, interval-tree, bioset, and mempool APIs.
- Request-path tests should cover read balancing, failfast reads, write-mostly devices, write-behind, bad-block splitting, nowait behavior, pref flush, discard, and atomic-write rejection over bad blocks.
- Error tests should cover read retry and correction, read-only array behavior, write error narrowing, bad-block set/clear, last-device failure, and `MD_FAILLAST_DEV`.
- Sync tests should cover clean-bitmap skipping, full sync, recovery to replacement, user check/repair mismatch accounting, clustered resync windows, abort at `max_sector`, and bad blocks on all in-sync devices.
- Management tests should cover hot add/remove, replacement promotion, resize with bitmap, disk-count reshape, quiesce/unquiesce, and RAID5-to-RAID1 takeover with two devices.
