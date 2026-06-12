# Research: sources/linux/drivers/md/raid10.h

## Purpose
This header defines the private data structures and state bits used by the MD RAID10 personality. It is the contract between `raid10.c`, the included RAID1/10 helper code, and MD core-facing logic that manipulates RAID10-specific bios, mirror slots, geometry, barriers, and reshape state.

## Important APIs/Data Structures
- `struct raid10_info` represents one RAID10 device slot with a primary `rdev`, optional `replacement`, and `head_position` used for read balancing.
- `struct r10conf` is the array-wide private configuration. It stores the owning `mddev`, mirror tables, current and previous geometry, copy count, reshape tracking, retry lists, pending write list, barrier counters, resync controls, mempools, bioset, thread pointer, and clustered resync window.
- `struct geom` inside `r10conf` records `raid_disks`, `near_copies`, `far_copies`, `far_offset`, `stride`, `far_set_size`, `chunk_shift`, and `chunk_mask`.
- `struct r10bio` is the per-I/O RAID10 tracking object. It records the master bio, virtual sector, sector count, state bits, selected read slot, retry list node, and a flexible `devs[]` array mapping each copy to a member bio, replacement bio or read rdev, physical address, and device number.
- `enum r10bio_state` defines per-operation flags such as `R10BIO_Uptodate`, `R10BIO_IsSync`, `R10BIO_IsRecover`, `R10BIO_IsReshape`, `R10BIO_ReadError`, `R10BIO_Returned`, `R10BIO_MadeGood`, `R10BIO_WriteError`, `R10BIO_Previous`, `R10BIO_FailFast`, and `R10BIO_Discard`.

## Control Flow
- Normal I/O paths allocate an `r10bio` from `r10conf.r10bio_pool`, fill in virtual sector and size, map `devs[]` through the geometry helpers in `raid10.c`, then use the state bits to route completions through normal, retry, read-error, write-error, discard, sync, recovery, or reshape handling.
- Resync and recovery allocate larger `r10bio` buffers from `r10buf_pool`. The same flexible `devs[]` model tracks read and write bios, with `repl_bio` used when replacement devices are present.
- Barrier and retry flow is centered in `r10conf`: foreground I/O increments `nr_pending`, background sync/reshape raises `barrier`, and `raid10d` drains `retry_list` and `bio_end_io_list`.
- During reshape, `r10conf.geo` and `r10conf.prev` describe the new and old layouts. `R10BIO_Previous` marks operations that must use the previous layout and old data offsets.

## Dependencies
- Requires MD core types such as `struct mddev`, `struct md_rdev`, and `struct md_thread`.
- Uses block-layer `struct bio`, `struct bio_set`, `struct bio_list`, and sector types.
- Uses kernel synchronization and memory helpers: spinlocks, seqlocks, atomics, wait queues, mempools, pages, lists, and RCU thread pointers.
- Depends on RAID10 implementation code to honor the header comment about safe access to `raid10_info.rdev`.

## Integration Points
- Included by `raid10.c`, which owns allocation, initialization, mapping, I/O dispatch, and cleanup of these structures.
- The `r10bio` shape is also expected by the included `raid1-10.c` helper code, which operates on shared RAID1/RAID10 bio conventions.
- `r10conf.thread` is used as a temporary RCU-protected handoff point before the MD core thread pointer is activated.
- Clustered MD support uses `cluster_sync_low` and `cluster_sync_high` to coordinate resync regions with other nodes.

## Risks
- The header explicitly warns that `raid10_info.rdev` may be set to `NULL` asynchronously. Callers must hold `mddev->reconfig_mutex`, be in resync/recovery/reshape context, or use RCU plus `nr_pending` pinning.
- The flexible `r10bio.devs[]` array must be allocated with enough slots for the active geometry. Allocation-size mismatches would corrupt adjacent memory.
- The `bio`/`repl_bio` union member in `struct r10dev` changes meaning for reads versus writes/resync. Misinterpreting it can leak bios, release the wrong rdev, or dereference an invalid pointer.
- Geometry fields must remain stable while used for mapping; reshape relies on both `geo` and `prev` being coherent.
- Barrier counters, list heads, and mempools in `r10conf` have lifecycle constraints that are enforced by implementation code rather than type safety.

## Test/Build Signals
- Build coverage comes from compiling `raid10.c` and the included RAID1/10 helper code against these structure definitions.
- Useful validation should stress rdev removal while reads are in flight, replacement promotion, reshape with old/new geometry, and resync buffer allocation with and without replacements.
- Static analysis should focus on flexible-array sizing, union use in `r10bio.devs[]`, and balanced reference/pending-count operations around `raid10_info.rdev`.
