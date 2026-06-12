# Research: sources/linux/fs/btrfs/space-info.c

## Purpose

`space-info.c` implements Btrfs space reservation and reclaim policy for the filesystem's logical allocation classes. It creates and maintains `btrfs_space_info` objects for system, metadata, data, mixed data+metadata, metadata remap, and zoned subgroups, then arbitrates reservations through `bytes_may_use`, ticket queues, overcommit rules, asynchronous reclaim workers, and periodic block-group reclaim.

The file is the ENOSPC control center for data and metadata reservations. It decides when a request can be satisfied immediately, when it should wait on a reservation ticket, when Btrfs can overcommit metadata against unallocated chunk space, when to flush delayed work, when to allocate chunks, and when to fail callers.

## Important APIs and Data Structures

- `struct reserve_ticket` is the internal wait object for blocked reservations. It tracks remaining `bytes`, terminal `error`, whether global reserve stealing is allowed, a queue node, a waitqueue, and a private spinlock.
- `btrfs_init_space_info()` creates the initial space-info set from superblock incompat features, including mixed groups and remap tree support.
- `btrfs_add_bg_to_space_info()` accounts a block group into its space-info totals and attaches it to the RAID-profile block-group list.
- `btrfs_find_space_info()` locates a space-info by block-group type flags.
- `btrfs_reserve_metadata_bytes()` and `btrfs_reserve_data_bytes()` are the exported reservation entry points.
- `btrfs_try_granting_tickets()` is called after space is freed or total space grows; it satisfies priority tickets first, then normal tickets.
- `btrfs_can_overcommit()` exposes the metadata overcommit calculation.
- `btrfs_init_async_reclaim_work()` wires `async_reclaim_work`, `async_data_reclaim_work`, and `preempt_reclaim_work` into `btrfs_fs_info`.
- `btrfs_calc_reclaim_threshold()`, `btrfs_reclaim_sweep()`, `btrfs_space_info_update_reclaimable()`, and `btrfs_set_periodic_reclaim_ready()` implement periodic block-group reclaim thresholding.
- `btrfs_return_free_space()` routes freed bytes first to the global reserve, then to waiting tickets.

## Control Flow

Initialization begins in `btrfs_init_space_info()`. It reads the superblock root and incompat flags, creates a system space-info, then creates either mixed data+metadata or separate metadata and data space infos. If the remap tree feature is present, it also creates metadata-remap space info. `create_space_info()` initializes counters, locks, ticket lists, RAID-profile lists, chunk size, reclaim thresholds, and sysfs entries; zoned filesystems also create data-relocation or tree-log subgroups.

Reservation requests enter `reserve_bytes()`. The function checks for transaction-context deadlock hazards, selects the metadata or data async reclaim worker, and tests whether the request can be charged immediately. Immediate success increments `bytes_may_use`. Metadata may overcommit against calculated unallocated space, but data and mixed data+metadata do not overcommit. Emergency reservations ignore `bytes_may_use` and only require physical logical space to remain.

If immediate reservation fails and the flush mode allows tickets, `reserve_bytes()` initializes a ticket. Normal flush modes append to `space_info->tickets` and queue async reclaim if not already flushing. Priority flush modes append to `priority_tickets` and the caller performs bounded reclaim itself. Successful non-ticketed metadata reservations may queue preemptive reclaim if reservation pressure crosses thresholds.

Async metadata reclaim is handled by `do_async_reclaim_metadata_space()`. It computes `to_reclaim`, then steps through delayed items, delayed refs, delalloc, chunk allocation, delayed iputs, transaction commit, and zoned reset states. Progress is measured with `tickets_id`; after repeated commit cycles without progress, tickets are failed or satisfied by allowed global reserve stealing.

Async data reclaim first forces data chunk allocation while possible, then walks a smaller state table: full delalloc flushing, delayed iputs, transaction commit, zoned reclaim/reset, and force chunk allocation. Data tickets are failed once the data space-info remains full after the reclaim sequence.

Priority reclaim uses `priority_reclaim_metadata_space()` or `priority_reclaim_data_space()`. These paths do not wait on the async worker; they run only flush states that are safe for the caller's reservation mode, then fail or satisfy the specific priority ticket.

Periodic reclaim is separate from reservation tickets. `btrfs_space_info_update_reclaimable()` marks a space-info ready once enough reclaimable bytes accumulate. `btrfs_reclaim_sweep()` scans eligible non-system space infos and RAID-profile block-group lists, marking block groups for reclaim when their used bytes fall below the static or dynamic threshold.

## Dependencies

This file includes Btrfs allocation, transaction, ordered-data, delayed-inode, free-space-cache, block-group, extent-tree, zoned, sysfs, and accessor headers. It depends on `struct btrfs_fs_info`, `struct btrfs_space_info`, `struct btrfs_block_group`, block reserve helpers, delayed item/ref runners, delalloc and ordered extent counters, chunk allocation, transaction commit, zoned reset/reclaim helpers, and free-space dumping.

Kernel dependencies include spinlocks, rw semaphores, wait queues, workqueues, RCU-protected device information accessed through other helpers, atomic/percpu counters, tracepoints, overflow-safe arithmetic, and list iteration.

## Integration Points

- `block-rsv.c` uses `btrfs_reserve_metadata_bytes()`, `btrfs_space_info_free_bytes_may_use()`, `btrfs_return_free_space()`, and `btrfs_try_granting_tickets()` to back metadata block reserves.
- Block-group setup calls `btrfs_add_bg_to_space_info()` so loaded or newly allocated block groups are represented in global allocation accounting.
- Mount/open code initializes space infos and async reclaim work through the exported initialization functions.
- Transaction and ENOSPC paths call `btrfs_dump_space_info()` or `btrfs_dump_space_info_for_trans_abort()` for diagnostics.
- `super.c` statfs uses `btrfs_account_ro_block_groups_free_space()` to avoid reporting readonly block-group space as available.
- Cleaner and zoned reclaim flows use `btrfs_reclaim_sweep()` to mark block groups for background relocation.

## Risks

- `space_info->lock` protects core counters and ticket lists. Updating counters outside the lock or without the generated update helpers can break trace coverage, underflow checks, and ticket granting.
- Ticket removal must reduce `reclaim_size` exactly once. Incorrect list handling can leave async reclaim running forever or leak reservations.
- `wait_reserve_ticket()` removes interrupted tickets before returning; missing that step would allow reclaim to grant bytes to a task that already failed, leaking `bytes_may_use`.
- Metadata overcommit intentionally excludes data and mixed groups. Extending overcommit to the wrong space type can make data allocations consume metadata safety margin.
- Flush modes are constrained by transaction context. Allowing transaction-committing flush states while `current->journal_info` is set risks deadlock.
- Zoned mode changes chunk sizing, final reclaim states, and subgroup handling. Non-zoned assumptions can cause ENOSPC or reuse violations on zoned devices.
- Preemptive reclaim tuning through `clamp` is workload-sensitive; overly aggressive flushing can hurt allocation locality, while weak flushing pushes more callers into ticket waits.

## Test/Build Signals

- Build coverage should include normal, mixed-group, remap-tree, and zoned configurations because initialization and reclaim states differ.
- ENOSPC stress should cover metadata immediate reservation, overcommit, normal tickets, priority tickets, emergency reservations, and global reserve stealing.
- Data-space tests should cover force chunk allocation, full data space ticket failure, and free-space inode priority reservations.
- Interrupt tests should verify killable waits return `-EINTR` without leaking `bytes_may_use`.
- Zoned tests should exercise `RESET_ZONES`, `RECLAIM_ZONES`, zone-aligned overcommit calculations, and zoned subgroups.
- Periodic reclaim tests should check static and dynamic thresholds, `periodic_reclaim_ready`, and block-group `reclaim_mark` behavior.
