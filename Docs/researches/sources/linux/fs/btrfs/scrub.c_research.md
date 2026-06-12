# Research: sources/linux/fs/btrfs/scrub.c

## Purpose

`scrub.c` implements Btrfs device scrub and the scrub-backed parts of device replacement. It walks committed device extents for one device, maps each device extent to its block group and chunk map, reads allocated logical sectors, verifies data checksums and metadata headers/checksums/generations, tries to repair bad sectors from alternate mirrors, records progress/errors, and optionally writes verified sectors to a replacement target device. It also validates superblock mirrors before ordinary scrub, handles RAID0/RAID10/RAID56 layout differences, honors scrub pause/cancel requests, throttles device IO, and has zoned-device write-pointer handling.

## Important APIs and Data Structures

The public functions exported by this file are `btrfs_scrub_dev()`, `btrfs_scrub_pause()`, `btrfs_scrub_continue()`, `btrfs_scrub_cancel()`, `btrfs_scrub_cancel_dev()`, and `btrfs_scrub_progress()`. `btrfs_scrub_dev()` is the main entry point: it validates the target device, allocates a `scrub_ctx`, acquires scrub workers, registers the context in `dev->scrub_ctx`, optionally scrubs superblocks, enumerates chunks, returns final progress, and tears down worker/context state. The pause, continue, cancel, cancel-by-device, and progress functions coordinate through `fs_info->scrub_lock`, `fs_info->scrub_pause_wait`, global scrub atomics, and `dev->scrub_ctx`.

`struct scrub_ctx` is the per-run state. It owns a fixed array of `SCRUB_TOTAL_STRIPES` reusable `struct scrub_stripe` objects, optional RAID56 data stripes, two reusable B-tree paths for extent and checksum lookup, cancellation state, read-only/device-replace mode flags, zoned write-pointer state, replacement target device state, and a spinlock-protected `btrfs_scrub_progress` snapshot.

`struct scrub_stripe` represents one `BTRFS_STRIPE_LEN` logical range. It stores folios used as read/write buffers, per-sector verification data, the block group, target device, logical and physical addresses, mirror number, extent counters, pending IO counters, repair wait queues, packed bitmaps, write-error bitmap, checksums, and a work item. Its packed bitmap tracks sectors with extents, metadata sectors, aggregate errors, IO errors, checksum errors, metadata header/checksum errors, and metadata generation errors.

`struct scrub_sector_verification` stores either a data checksum pointer into the stripe checksum buffer or the expected metadata generation. `struct scrub_error_records` snapshots the initial error bitmap and category counts so repair outcomes can be reported and accounted accurately. `struct scrub_warning` carries context used to resolve logical errors back to metadata backrefs or file paths for warning messages.

Constants shape batching and memory use: `SCRUB_STRIPES_PER_GROUP` submits eight stripes together, `SCRUB_GROUPS_PER_SCTX` keeps sixteen groups per context, and `SCRUB_TOTAL_STRIPES` is the total in-flight stripe capacity. `SCRUB_MAX_SECTORS_PER_BLOCK` guards metadata verification against maximum supported node size.

## Control Flow

The top-level flow starts in `btrfs_scrub_dev()`. It creates the scrub context, starts or references the shared scrub workqueue, locates the device under `device_list_mutex`, rejects conflicting scrubs or device-replace operations, records `dev->scrub_ctx`, enters NOFS allocation mode, optionally validates superblock mirrors with `scrub_supers()`, and calls `scrub_enumerate_chunks()`.

`scrub_enumerate_chunks()` walks `BTRFS_DEV_EXTENT_KEY` items in the committed device tree for the target device and requested physical range. For each device extent, it looks up the owning block group, skips stale or removed groups, freezes the block group, pauses safely around making the group read-only, and for device replace waits for nocow/ordered writes. It updates device-replace cursors, calls `scrub_chunk()`, restores read-write state when appropriate, unfreezes and releases the block group, and advances to the next device extent.

`scrub_chunk()` finds the chunk map for the block group and identifies map stripes matching the target device and physical offset. Each matching stripe is passed to `scrub_stripe()`, which dispatches by profile. Simple mirrored profiles use `scrub_simple_mirror()` across the whole block group. RAID0/RAID10 use `scrub_simple_stripe()` to iterate only the target physical stripe positions. RAID56 allocates temporary data stripes, iterates physical stripes, treats parity stripes through `scrub_raid56_parity_stripe()`, and treats data stripes through `scrub_simple_mirror()`.

`scrub_simple_mirror()` advances through logical ranges by repeatedly calling `queue_scrub_stripe()`. `queue_scrub_stripe()` resets a reusable stripe, fills it with the next allocated logical stripe via `scrub_find_fill_first_stripe()`, queues grouped initial reads after every `SCRUB_STRIPES_PER_GROUP`, and flushes all stripes when capacity is exhausted. `scrub_find_fill_first_stripe()` uses committed extent and checksum roots to find extent items overlapping the stripe, marks covered sectors and metadata sectors, stores metadata generations, and attaches data checksum pointers when checksums exist.

Initial IO is submitted by `submit_initial_group_read()` and `scrub_submit_initial_read()`. The normal path builds a read bio covering the stripe range inside the chunk boundary. When the RAID stripe tree needs special handling, `scrub_submit_extent_sector_read()` maps and reads only sectors with extents, manually splitting at mapping boundaries. Read completion in `scrub_read_endio()` marks IO errors or clears IO-error bits, drops the bio, decrements pending IO, and when the stripe's initial reads are done queues `scrub_stripe_read_repair_worker()` on `fs_info->scrub_workers`.

`scrub_stripe_read_repair_worker()` waits for reads, verifies every covered sector, snapshots initial error state, and attempts repair. First it reads failed sectors from each alternate mirror in large blocks, verifying after each mirror. If errors remain, it retries all mirrors sector-by-sector. Repaired sectors are written back in-place with `scrub_write_sectors()` unless the run is read-only or the filesystem is zoned, where the affected zone is queued for repair instead. The worker then reports errors/statistics, sets `SCRUB_STRIPE_FLAG_REPAIR_DONE`, and wakes waiters.

Verification splits into metadata and data checks. `scrub_verify_one_metadata()` validates tree block bytenr, fsid, chunk-tree UUID, checksum over the whole metadata block, and expected generation. `scrub_verify_one_sector()` skips unused sectors and IO-error sectors, delegates metadata checks by tree block, and for data sectors either trusts no-checksum extents or calls `btrfs_check_block_csum()`.

`flush_scrub_stripes()` submits any partially filled group, waits for all queued repair workers, and performs the device-replace copy phase. In device replace, unrepaired metadata aborts the copy. Otherwise it writes all good extent-covered sectors to the replacement target, waits for writes, updates `last_physical`, and resets stripes for reuse. Writes use `scrub_write_sectors()`, `scrub_submit_write_bio()`, and `scrub_write_endio()`; zoned writes serialize queue depth and update/repair the target write pointer.

RAID56 parity scrub is handled specially. `scrub_raid56_parity_stripe()` fills and verifies all data stripes in a full stripe, suppressing per-data-stripe reporting. If any extent-covered sector remains unrepaired, it aborts parity scrub. Otherwise it builds an extent bitmap and calls `scrub_raid56_cached_parity()`, which allocates a RAID56 scrub rbio, caches already-read data folios, and asks RAID56 code to verify/regenerate parity.

Cancellation and pausing are polled at major loop points through `should_cancel_scrub()` and `scrub_blocked_if_needed()`. Cancellation returns `-ECANCELED` for explicit user cancellation or `-EINTR` for freeze/signal conditions. Pause/continue use `scrub_pause_req`, `scrubs_paused`, `scrubs_running`, and `scrub_pause_wait` to let transaction commits and filesystem freeze coordinate with scrub.

## Dependencies

This file is tightly coupled to Btrfs internals through headers such as `ctree.h`, `volumes.h`, `disk-io.h`, `ordered-data.h`, `transaction.h`, `backref.h`, `extent_io.h`, `dev-replace.h`, `raid56.h`, `block-group.h`, `zoned.h`, `fs.h`, `accessors.h`, `file-item.h`, `scrub.h`, and `raid-stripe-tree.h`. It depends on Btrfs device lookup, chunk mapping, extent-tree and checksum-tree lookup, backref walking, bio allocation/submission, RAID56 parity helpers, block-group lifetime and read-only state, dev-replace cursor/state management, zoned-device helpers, transaction commit, superblock validation, and device statistics.

Linux kernel dependencies include block-layer bios, blk plugs, workqueues, folios/pages, wait queues, atomics/refcounts, mutexes/spinlocks/rwsems, freezer/signal checks, rate-limited logging, NOFS allocation context, bitmap helpers, and scheduler throttling.

## Integration Points

The file integrates with ioctl or higher-level scrub control through the functions declared in `scrub.h`. It stores active scrub state in `btrfs_device::scrub_ctx`, global running/paused/cancel counters in `btrfs_fs_info`, and a shared `fs_info->scrub_workers` workqueue. Device replacement reuses scrub enumeration and verification but changes read mirror selection, writeback destination, progress cursor updates, and zoned write-pointer synchronization.

Extent and checksum lookups use committed roots (`search_commit_root` and `skip_locking`) so scrub checks stable on-disk state rather than current mutable trees. The block-group integration freezes groups and, where necessary, marks them read-only to keep extent ownership and RAID56 parity assumptions stable while scrub is running. Error reporting integrates with Btrfs backref resolution to print metadata tree references or data inode paths, and with device stats to increment read, write, corruption, and generation error counters.

The IO path relies on `btrfs_submit_bbio()` for logical-to-physical read submission and `btrfs_submit_repair_write()` for mirror-targeted repair or replace writes. RAID stripe tree mappings are accounted for during initial reads by asking `btrfs_map_block()` for boundaries. RAID56 parity verification delegates parity-specific work to `raid56_parity_*` helpers rather than trying to reconstruct parity locally.

## Risks

Concurrency is the dominant risk. The code coordinates active scrub, transaction commits, filesystem freeze, device replace, block-group deletion, nocow writes, ordered writes, and workqueue completions. Missing a pause, wakeup, reference, or block-group state transition can deadlock, race with block-group reuse, or expose stale extent mappings.

Repair correctness depends on the packed bitmaps and per-sector verification state staying synchronized. A wrong sector offset, stale checksum pointer, incorrect metadata generation, or missing bitmap reset can lead to false positives, missed corruption, or writing bad data back to a mirror or replacement device.

Device replacement has higher corruption risk than read-only scrub because it copies commit-tree data to a target device while live writes may exist. The code mitigates this by requiring block-group read-only state, waiting for nocow and ordered writes, aborting on unrepaired metadata, and tracking dev-replace write errors.

RAID56 and RAID stripe tree paths have layout-specific risk. RAID56 parity scrub uses full-stripe data caching and must not regenerate parity when any data stripe remains corrupt. Stripe tree reads can see `-ENODATA` for preallocated extents and must distinguish that from real mapping errors.

Zoned-device support is sensitive to write-pointer ordering. Replacement writes serialize, fill gaps with zeroout where needed, synchronize target write pointers after a stripe, and queue zone repair rather than in-place repair for ordinary zoned scrub. Incorrect sequencing can violate zoned write constraints.

Error reporting is intentionally rate limited and sometimes best-effort. If logical-to-physical remapping for reporting fails, detailed device/path warnings are skipped while aggregate progress still updates.

## Test and Build Signals

Build signals include successful compilation of this file with all Btrfs internal APIs, particularly folio allocation helpers, `btrfs_bio` helpers, RAID56 helpers, zoned helpers, and the `btrfs_scrub_progress` fields. The ASSERTs in this file document important invariants: node size must fit within a stripe, each stripe sector count must fit in the packed bitmap word, initialized stripes must have block group and mirror data, pending IO must reach zero before repair reads, and RAID profile dispatch must match the expected map shape.

Runtime test signals should cover ordinary scrub, read-only scrub, repair scrub on mirrored profiles, device replacement, cancellation, pause/continue during transaction commit or freeze, missing or read-only devices, superblock checksum/generation errors, checksum-less data extents, metadata header/checksum/generation errors, active swapfile block-group skip, scrub throttling, and progress queries while scrub is active and inactive.

Profile-specific coverage should include SINGLE/DUP/RAID1/RAID1C, RAID0, RAID10, RAID56 data and parity stripes, RAID stripe tree mappings including preallocated extents, and block-group removal races. Zoned coverage should include sequential target devices, write-pointer gap filling, block-group-to-copy filtering, and zone repair scheduling. Failure-injection signals should validate ENOMEM during context/stripe allocation, bio read/write failures, checksum mismatches, dev-replace write errors, and cancellation during chunk enumeration or stripe processing.
