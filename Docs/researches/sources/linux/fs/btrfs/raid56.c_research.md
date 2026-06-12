# Research: sources/linux/fs/btrfs/raid56.c

## Purpose
This file implements Btrfs RAID5/RAID6 parity I/O. It handles full-stripe and read-modify-write parity writes, failed-read reconstruction, degraded write recovery, stripe locking and merging, stripe cache reuse, checksum-assisted verification, parity scrub repair, and device-replace duplication for RAID56 stripes.

## Important APIs/Data Structures
- Public entry points are `raid56_parity_write`, `raid56_parity_recover`, `raid56_parity_alloc_scrub_rbio`, `raid56_parity_submit_scrub_rbio`, `raid56_parity_cache_data_folios`, `btrfs_alloc_stripe_hash_table`, and `btrfs_free_stripe_hash_table`.
- `struct btrfs_stripe_hash_table` and `struct btrfs_stripe_hash` implement per-full-stripe locking plus an LRU stripe cache.
- `struct btrfs_raid_bio` is allocated by `alloc_rbio()` and holds the full-stripe geometry, original bios, internal pages, paddr indexes, error bitmaps, cached-state bitmaps, checksum buffers, and async work item.
- State bits include `RBIO_RMW_LOCKED_BIT`, `RBIO_CACHE_BIT`, and `RBIO_CACHE_READY_BIT`.
- Core helpers include `lock_stripe_add`, `unlock_stripe`, `rmw_rbio`, `recover_rbio`, `recover_sectors`, `generate_pq_vertical`, `rmw_assemble_write_bios`, `finish_parity_scrub`, and `scrub_rbio`.

## Control Flow
Stripe-hash setup happens at mount with `btrfs_alloc_stripe_hash_table()`, which creates bucket locks and a cache list. Unmount calls `btrfs_free_stripe_hash_table()`, which clears cached rbios before freeing the table.

`raid56_parity_write()` allocates an rbio, records the original bio, and either collects partial writes in the current block plug or queues `rmw_rbio_work()`. `raid_unplug()` sorts plugged rbios, merges adjacent work for the same full stripe when safe, and starts RMW work. `lock_stripe_add()` serializes all operations for one full stripe: it can steal pages from a cached rbio, merge with the active owner, append to the owner plug list, or install the new rbio as lock owner.

`rmw_rbio()` allocates parity pages first. Full-stripe writes can skip disk reads, while partial writes allocate data pages, read all needed data/parity sectors, verify data checksums when available, and recover any degraded or corrupt sectors. It then locks the rbio against more bio merges, caches partial-stripe data if suitable, regenerates P/Q for each vertical stripe, assembles write bios for changed data and parity sectors, duplicates writes to a replace target when required, waits for completions, and finishes all original bios.

`raid56_parity_recover()` handles failed reads. It marks the failed range in `error_bitmap`, optionally marks an extra RAID6 failure for retry mirrors greater than 2, and queues `recover_rbio_work()`. `recover_rbio()` reads every nonfailed sector directly from disk, then `recover_sectors()` reconstructs each failed vertical stripe using RAID5 XOR or RAID6 syndrome recovery and verifies rebuilt data against checksums when checksums exist.

Scrub starts with `raid56_parity_alloc_scrub_rbio()`, which creates a parity-scrub rbio for a selected parity device and copies the data-sector bitmap. `raid56_parity_cache_data_folios()` can preload known-good data into internal pages. `scrub_rbio()` reads missing sectors, recovers failed data if possible, verifies the target parity stripe against regenerated parity, repairs mismatches in memory, and writes only sectors whose parity differed. Device replace duplicates the repaired parity write to the replacement stripe.

## Dependencies
This file depends on Linux block bio submission/completion, workqueues, page allocation, local kmap, bitmaps, list sorting, hashing, RAID6 PQ library, XOR helpers, wait queues, and atomic/refcount primitives. Btrfs dependencies include `btrfs_io_context` stripe maps, device replacement metadata, filesystem sectorsize and checksum configuration, async worker pools, checksum lookup and calculation, bio iteration helpers, and tracepoints for RAID56 reads and writes.

## Integration Points
- The generic Btrfs bio layer calls write and read-recovery entry points after logical-to-physical mapping identifies RAID56 layout.
- Scrub/device-replace paths allocate scrub rbios, optionally provide known-good folios, and submit parity-scrub work through this file.
- Mount/unmount lifecycle owns the stripe hash table through `btrfs_fs_info`.
- Checksum integration comes from `btrfs_lookup_csums_bitmap()` and `btrfs_calculate_block_csum_pages()` so RMW reads and rebuilds can detect stale or corrupt data.
- Trace integration emits `trace_call__raid56_read` and `trace_call__raid56_write` with physical device/stripe context.

## Risks
- Stripe locking is subtle: active rbios, cached rbios, and pending plug-list rbios share `hash_list`, `stripe_cache`, refs, and `bio_list_lock`. Incorrect ordering can lead to double completion, leaked rbios, or concurrent writes to the same stripe.
- Partial writes rely on reading all old data and parity before regenerating P/Q. If checksums cannot be loaded, the code warns that the sub-stripe write is less safe because stale data may be undetected.
- Error accounting is per-sector and per-vertical-stripe. Missing devices, bio I/O errors, and checksum mismatches all feed `error_bitmap`; exceeding `bioc->max_errors` must fail the operation.
- Recovery uses paddr indexing across bio pages and internal stripe pages, with extra complexity when sectorsize exceeds page size. `sector_nsteps` mistakes can corrupt data or parity.
- Cached rbios are reused only after internal pages are fully uptodate. Cache removal and stealing must preserve page ownership and bitmap state.
- Scrub cannot always repair data while scrubbing parity because the parity under test is not trusted; RAID5 parity-scrub repair is more constrained than normal recovery.

## Test/Build Signals
- Build signals include successful linkage against Linux RAID6/XOR helpers, Btrfs tracepoints, checksum helpers, and all `raid56.h` declarations.
- Write tests should cover full-stripe writes, partial RMW writes, plugged write merging, cache hit/steal behavior, missing-device degraded writes, and device-replace write duplication.
- Read-recovery tests should inject I/O errors and checksum mismatches for RAID5 and RAID6, including RAID6 alternate mirror retry paths.
- Scrub tests should cover parity mismatch repair, known-good folio caching, missing sectors, replacement targets, and cases that exceed recovery tolerance.
- Runtime signals include original bio completion status, device error propagation through `BLK_STS_*`, RAID56 tracepoints, rate-limited checksum-safety warnings, and assertion coverage for stripe geometry.
