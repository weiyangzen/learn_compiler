# Research: sources/linux/fs/btrfs/bio.c

## Purpose
This file is the Btrfs high-level bio submission, completion, checksum, mirror, RAID56, zone-append, and repair layer. It wraps block-layer `struct bio` objects in `struct btrfs_bio`, maps logical ranges to physical device stripes, splits bios at mapping or zone boundaries, performs data checksumming, handles end I/O in task context, and repairs bad reads by retrying alternate mirrors and writing good data back.

## Important APIs/Data Structures
- Public APIs are `btrfs_bio_init`, `btrfs_bio_alloc`, `btrfs_bio_end_io`, `btrfs_submit_bbio`, `btrfs_submit_repair_write`, `btrfs_repair_io_failure`, `btrfs_bioset_init`, and `btrfs_bioset_exit`.
- Static pools include `btrfs_bioset` for normal `btrfs_bio` allocations, `btrfs_clone_bioset` for split or mirrored clone bios, `btrfs_repair_bioset` for repair reads, and `btrfs_failed_bio_pool` for tracking failed read repairs.
- `struct btrfs_failed_bio` records the original failed `btrfs_bio`, mirror count, and outstanding repair count.
- `struct async_submit_bio` captures a bio plus mapping context for checksum workqueue submission.
- Important helpers include `is_data_bbio`, `bbio_has_ordered_extent`, `btrfs_split_bio`, `btrfs_check_read_bio`, `repair_one_sector`, `btrfs_submit_chunk`, `btrfs_submit_bio`, `btrfs_submit_dev_bio`, and the end I/O work functions.

## Control Flow
Allocation starts with `btrfs_bio_alloc`, which allocates from `btrfs_bioset` and initializes Btrfs-specific fields. `btrfs_submit_bbio` asserts alignment and repeatedly calls `btrfs_submit_chunk` until the logical bio range has been completely mapped and submitted.

`btrfs_submit_chunk` maps the current logical range with `btrfs_map_block`, records original logical addresses for data writes, decides whether zone append is allowed, splits the bio when the mapping covers only part of the range, preloads checksums for data reads, computes or asynchronously schedules checksums for data/metadata writes, optionally allocates dummy sums for zoned no-datasum writes, and then calls `btrfs_submit_bio`.

`btrfs_submit_bio` chooses the physical submission path. A single stripe goes directly to `btrfs_submit_dev_bio`; RAID56 read recovery or parity writes go through the RAID56 helpers; mirrored writes submit one original bio plus clone bios to all stripes and aggregate failures through the `btrfs_io_context`.

Completion is normalized into task context. Device completions call `btrfs_simple_end_io`, `btrfs_raid56_end_io`, `btrfs_orig_write_end_io`, or `btrfs_clone_write_end_io`, which queue work when needed, decrement bio counters, log device errors, aggregate mirror write results, record zoned physical locations, and eventually call `btrfs_bio_end_io`.

Data reads run through `btrfs_check_read_bio`, which verifies sector checksums. Failed sectors allocate `btrfs_failed_bio` state and `repair_one_sector` submits repair reads to alternate mirrors. `btrfs_end_repair_bio` validates the repair read, rotates through mirrors, and calls `btrfs_repair_io_failure` to write known-good data back to bad mirrors.

## Dependencies
This file depends on Linux block-layer bio, bioset, mempool, workqueue, blkcg punt submission, atomic/refcount primitives, and task-context completion semantics. Btrfs dependencies include logical-to-physical mapping from `volumes.h`, RAID56 helpers, checksum helpers from file-item/tree code, ordered extents, async worker infrastructure, device replacement, zoned block support, and raid-stripe-tree state.

## Integration Points
- Filesystem read/write paths allocate `struct btrfs_bio`, fill pages, and submit through `btrfs_submit_bbio`.
- Ordered extents integrate with write bios: split bios hold extra ordered refs, completion drops them after the higher-level end I/O callback runs, and raid-stripe-tree bioc entries can be attached to ordered extents.
- Data checksumming integrates with `btrfs_lookup_bio_sums`, `btrfs_data_csum_ok`, `btrfs_csum_one_bio`, `btree_csum_one_bio`, and ordered checksum insertion later in the write completion path.
- Device mapping and error accounting integrate with `btrfs_map_block`, `btrfs_map_repair_block`, `btrfs_io_context`, `btrfs_device`, missing/writeable device state, and per-device error stats.
- Zoned filesystems integrate through zone append conversion, max append sizing, dummy sums for no-datasum writes, `btrfs_record_physical_zoned`, and `btrfs_repair_one_zone`.
- Repair and scrub paths can bypass normal multi-copy submission using `btrfs_submit_repair_write` or direct `btrfs_repair_io_failure`.

## Risks
- Split bios share original completion state through `pending_ios`, `private`, and `status`; mishandling these fields can double-complete or lose the first error.
- Data read repair depends on `saved_iter`, checksum buffers, mirror numbering, and per-sector physical page arrays staying consistent across retries.
- Mirrored writes deliberately treat errors as fatal only when they exceed `bioc->max_errors`; changing aggregation can incorrectly fail or hide degraded writes.
- Async checksum submission must preserve the mapping context and issue from the owning cgroup using `REQ_BTRFS_CGROUP_PUNT`.
- Zoned writes have strict ordering and alignment constraints; `btrfs_append_map_length` rounds split points to sectorsize to avoid invalid unaligned I/O.
- Repair writes bypass the normal multi-copy path by design. They must validate mirror number, readonly state, zone repair eligibility, and device replace redirection.

## Test/Build Signals
- Build signals include successful initialization of all three biosets plus the failed-bio mempool through `btrfs_bioset_init`, and references from Btrfs read/write, scrub, zoned, RAID56, and device-replace code.
- Functional tests should cover single-stripe reads/writes, mirrored writes with tolerated device failures, RAID56 reads and writes, bio splitting across chunk boundaries, async and sync checksum paths, metadata checksums, no-datasum writes, and cgroup-punted async submissions.
- Repair tests should inject read I/O errors and checksum mismatches, verify alternate mirror reads, ensure bad mirrors are rewritten, and confirm the original bio completes only after all repair work finishes.
- Zoned tests should verify zone append conversion, physical address recording, max append splitting, and dummy-sum allocation for no-datasum zoned writes.
- Observable failure signals include `BLK_STS_*` propagation, device stat increments for read/write/flush errors, rate-limited correction messages, debug messages for exhausted mirrors, and alignment assertions.
