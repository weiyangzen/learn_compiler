# Research: sources/linux/drivers/md/raid10.c

## Purpose
This file implements the Linux MD RAID10 personality. It combines striped placement and mirrored copies for normal I/O, discard, resync, recovery, reshape, disk add/remove, array sizing, takeover from RAID0, and module registration.

## Important APIs/Data Structures
- Public personality hooks are collected in `raid10_personality`: `raid10_make_request`, `raid10_run`, `raid10_free`, `raid10_status`, `raid10_error`, `raid10_add_disk`, `raid10_remove_disk`, `raid10_spare_active`, `raid10_sync_request`, `raid10_quiesce`, `raid10_size`, `raid10_resize`, `raid10_takeover`, `raid10_check_reshape`, `raid10_start_reshape`, `raid10_finish_reshape`, and `raid10_update_reshape_pos`.
- Core private state comes from `struct r10conf` and `struct r10bio` in `raid10.h`; this file allocates them through `setup_conf`, `r10bio_pool_alloc`, and `r10buf_pool_alloc`.
- Geometry helpers `setup_geo`, `calc_sectors`, `raid10_size`, `__raid10_find_phys`, `raid10_find_phys`, and `raid10_find_virt` translate between array sectors and per-device addresses for near, far, offset, and far-set layouts.
- I/O coordination uses `resync_lock`, `wait_barrier`, `nr_pending`, `nr_waiting`, `barrier`, `retry_list`, `bio_end_io_list`, `pending_bio_list`, and `raid10d`.
- Disk health and recovery depend on MD flags such as `In_sync`, `Faulty`, `WriteErrorSeen`, `WantReplacement`, `Replacement`, `MD_RECOVERY_SYNC`, `MD_RECOVERY_RESHAPE`, and `MD_SB_CHANGE_*`.

## Control Flow
- `raid10_run` builds or activates `r10conf`, attaches member `md_rdev` objects to mirror slots, validates that every data block has at least one readable copy, sets queue limits, computes array size, and starts reshape if metadata says one is in progress.
- `raid10_make_request` handles flush and discard first, starts MD write accounting, splits requests at chunk boundaries when needed, and sends normal bios through `__make_request`.
- Reads allocate an `r10bio`, wait for barriers and reshape boundaries, call `read_balance` to pick a suitable mirror, clone the bio onto the selected member, and complete through `raid10_end_read_request`. Read errors are queued to `raid10d`, which may freeze the array, repair from another mirror, mark bad blocks, or retry on another copy.
- Writes map all physical copies, wait for blocked devices and bad-block constraints, possibly split around bad ranges, clone the write to every live primary and replacement copy, queue through the RAID1/10 plug path, and complete through `raid10_end_write_request`.
- Discards use a special path for large stripe-aligned ranges outside reshape. The code computes per-disk discard ranges and may create chained `r10bio` objects for far layouts.
- Resync and recovery share `raid10_sync_request` but follow different strategies: resync walks virtual sectors and compares all copies, while recovery walks device sectors and reconstructs missing or replacement members from a readable mirror.
- Reshape uses `raid10_check_reshape`, `raid10_start_reshape`, `reshape_request`, `reshape_request_write`, and `end_reshape` to copy old-layout chunks into the new layout while preserving a metadata `reshape_safe` checkpoint to avoid overwrite hazards.

## Dependencies
- Includes MD core headers `md.h`, `md-bitmap.h`, `md-cluster.h`, RAID layout support `raid0.h`, and the shared RAID1/10 helper implementation `raid1-10.c`.
- Uses block-layer bio cloning, splitting, plugging, queue-limit, flush, discard, and submit APIs.
- Uses MD bitmap callbacks for dirty-region tracking, MD cluster callbacks for resync/reshape exclusion windows, and MD bad-block helpers for read/write error containment.
- Uses kernel synchronization primitives including spinlocks, seqlocks, atomics, wait queues, RCU-assigned threads, mempools, biosets, and module registration.

## Integration Points
- Registers as MD personality `ID_RAID10` with module aliases `md-personality-9`, `md-raid10`, and `md-level-10`.
- The MD core calls the personality hooks for array lifecycle, request dispatch, status reporting, recovery, reshape, and disk management.
- Resync/recovery integrates with MD bitmaps through `md_bitmap_start_sync`, `md_bitmap_end_sync`, and bitmap resize callbacks during reshape.
- Clustered MD integration appears in normal write exclusion checks, resync window updates, reshape position updates, and bitmap resize coordination.
- The file relies on RAID1 helper routines for shared write plugging, flush preparation, write submission, end I/O handling, and takeover helpers included from `raid1-10.c`.

## Risks
- Geometry translation is central to data correctness; mistakes in near/far/offset/far-set calculations can map reads, writes, discards, or reshape copies to the wrong sectors.
- Barrier accounting must balance `wait_barrier`, `allow_barrier`, `raise_barrier`, and `lower_barrier`; leaks or early releases can deadlock, starve normal I/O, or let background I/O race with user I/O.
- `raid10_info.rdev` can be cleared asynchronously, so stale member pointers and pending-reference handling are high-risk, especially in read retry and remove-disk paths.
- Reshape safety depends on `offset_diff`, `reshape_safe`, metadata checkpoints, and direction-specific address calculations. A bug can overwrite data that still needs to be read after a crash.
- Error paths are layered: bio errors, bad-block recording failure, replacement failure, and array-degraded decisions all interact with MD flags. Partial progress must still end bios and release rdev references.
- Discard handling deliberately has limitations and falls back for reshape or small/unaligned regions; optimized discard bugs could produce holes for far-offset layouts.

## Test/Build Signals
- Build signals include successful compilation of the `raid10_personality` hooks against MD core APIs and module aliases.
- Important runtime coverage includes normal reads and writes across chunk boundaries, all supported layouts, degraded reads, write errors, bad-block narrowing, replacement recovery, discard fallback and optimized discard, and failfast behavior.
- Resync/recovery tests should cover clean skip, bitmap-driven recovery, full sync, replacement completion, read errors during recovery, clustered resync windows, and abort paths.
- Reshape tests should cover layout/chunk/device-count changes, forward and backward reshape, restart from checkpoint, metadata update timing, bitmap resize, and clustered reshape position updates.
