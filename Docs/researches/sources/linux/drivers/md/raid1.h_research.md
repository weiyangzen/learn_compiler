# Research: sources/linux/drivers/md/raid1.h

## Purpose

`raid1.h` declares the private data model and state bits used by the MD RAID1 personality. It defines mirror metadata, per-array state, per-I/O state, and the barrier-bucket mapping used to coordinate normal and resync I/O.

## Important APIs/Data Structures

- `BARRIER_UNIT_SECTOR_BITS` and `BARRIER_UNIT_SECTOR_SIZE` define 64 MiB barrier units.
- `BARRIER_BUCKETS_NR_BITS` and `BARRIER_BUCKETS_NR` size the per-bucket atomic arrays so each array occupies one memory page.
- `struct raid1_info` stores one mirror slot's `md_rdev`, current head position, and sequential-read tracking fields.
- `struct r1conf` stores RAID1 array state: `mddev`, `mirrors`, disk counts, `device_lock`, retry lists, pending write list, barrier wait queue and bucket arrays, fullsync flag, mempools, split bioset, repair page, worker thread pointer, and clustered sync window bounds.
- `struct r1bio` is the per-operation object used for normal and sync I/O. It contains completion counters, logical sector range, state bits, master bio, selected read disk, retry linkage, optional write-behind master copy, and a flexible array of per-mirror bios.
- `enum r1bio_state` defines flags such as `R1BIO_Uptodate`, `R1BIO_IsSync`, `R1BIO_BehindIO`, `R1BIO_ReadError`, `R1BIO_Returned`, `R1BIO_MadeGood`, `R1BIO_WriteError`, and `R1BIO_FailFast`.
- `sector_to_idx()` hashes a sector's barrier unit into a barrier-bucket index.

## Control Flow

This header has no standalone runtime flow. `raid1.c` allocates `r1conf`, fills `mirrors`, creates `r1bio` objects from `r1bio_pool`, tracks I/O state through `r1bio.state`, and uses `sector_to_idx()` whenever it updates barrier bucket counters. The header comments also define the safe access rules for `raid1_info.rdev`, which directly shape removal, request, and resync control flow in the implementation.

## Dependencies

The header relies on kernel types supplied by includers, including `struct mddev`, `struct md_rdev`, `struct md_thread`, `struct bio`, `struct page`, `mempool_t`, `struct bio_set`, atomics, spinlocks, wait queues, list heads, `sector_t`, and hashing helpers. It is guarded by `_RAID1_H`.

## Integration Points

- `raid1.c` includes this file as the authoritative private ABI between the RAID1 request, retry, resync, and management paths.
- `mddev->private` points to `struct r1conf` for all RAID1 personality callbacks.
- Per-rdev pending references and RCU access rules in the comment integrate with hot-remove safety.
- Barrier arrays integrate normal I/O, sync I/O, freeze/quiesce, retry queue accounting, and reshape/removal synchronization.
- `r1bio` state bits are consumed by end I/O callbacks and `raid1d()` to decide whether to complete, retry, repair, clear bad blocks, or continue sync writes.

## Risks

- `struct r1bio` ends with a flexible `bios[]` array and explicitly forbids adding fields after it; allocation sizes must use `offsetof(struct r1bio, bios[raid_disks * 2])`.
- The `rdev` access contract is safety-critical because removal can asynchronously set mirror slots to `NULL`.
- Barrier bucket hashing means unrelated sectors can share a bucket; accounting must tolerate collisions without losing exclusion guarantees.
- State bits are shared across IRQ completion and thread context, so each bit's meaning must remain stable across normal I/O and sync I/O paths.

## Test/Build Signals

- Compile coverage should catch structure layout or allocation-size mismatches in `raid1.c`.
- Concurrency tests should stress hot remove, replacement promotion, reshape, quiesce, and sync while normal I/O is active to validate `rdev` and barrier rules.
- I/O tests should observe transitions of `R1BIO_ReadError`, `R1BIO_WriteError`, `R1BIO_MadeGood`, and `R1BIO_Returned` through retry and completion paths.
- Sync tests should cover many sector ranges so `sector_to_idx()` bucket hashing and barrier accounting are exercised across multiple buckets.
