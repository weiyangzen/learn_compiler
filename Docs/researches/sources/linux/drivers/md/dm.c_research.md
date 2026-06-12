# Research: sources/linux/drivers/md/dm.c

## Purpose

`dm.c` is the Device Mapper core driver. It registers the DM block major, creates and destroys mapped devices, binds and swaps mapping tables, receives bios from the block layer, splits/clones/maps them to targets, tracks completion and accounting, implements suspend/resume and deferred I/O, forwards selected ioctls and persistent reservation operations, and exposes block/DAX operations.

## Important APIs/Data Structures

- `struct clone_info` is per-submission state for splitting an original bio across targets.
- `struct dm_io` and `struct dm_target_io` are used through mempools to track original bios, cloned bios, target association, accounting, status, and pending clone counts.
- `struct table_device` wraps an opened lower block device with refcounting and holder relationships.
- Global state includes the minor `idr`, `_minor_lock`, module parameters (`major`, `reserved_bio_based_ios`, `dm_numa_node`, `swap_bios`), static keys for stats/swap/zoned support, and deferred-remove work.
- Public core APIs include `dm_create()`, `dm_destroy()`, `dm_get_md()`, `dm_get()`/`dm_put()`, `dm_swap_table()`, `dm_suspend()`, `dm_resume()`, `dm_get_table_device()`, `dm_put_table_device()`, `dm_accept_partial_bio()`, and `dm_submit_bio_remap()`.
- Block operation tables are `dm_blk_dops` for bio-based devices and `dm_rq_blk_dops` for request-based devices.

## Control Flow

Module initialization runs a staged list of init functions for local block registration, targets, built-in linear/stripe targets, DM I/O helpers, kcopyd, ioctl interface, and statistics. Device creation allocates a minor, `gendisk`, workqueue, SRCU barrier, pending-I/O counters, mempools, optional DAX device, and sysfs/statistics state.

Bio submission enters `dm_submit_bio()`, obtains the live table under SRCU, queues I/O if suspend is blocking submissions, and otherwise calls `dm_split_and_process_bio()`. That function handles abnormal I/O splitting, zoned write plugging, NOWAIT allocation rules, preflush processing, zone reset-all special handling, target lookup, max-I/O-boundary splitting, clone allocation, and target `.map` invocation through `__map_bio()`. Target return codes decide whether the clone was submitted, remapped, killed, or requeued.

Completion enters `clone_endio()`, runs target `end_io`, handles discard/write-zeroes fallback disabling, adjusts zone append completions when needed, manages swap-bio semaphores, frees target I/O wrappers, and decrements `dm_io` pending references. `dm_io_complete()` handles requeue, accounting, pending-I/O counters, wakeups, preflush-with-data reissue, and final `bio_endio()`.

Table binding and swapping are serialized by `suspend_lock`. `__bind()` sets disk capacity, applies queue restrictions, installs callbacks, swaps mempools, and publishes the table through RCU. Suspend blocks new I/O, runs target presuspend hooks, optionally freezes the filesystem, waits for inflight I/O, stops request queues, and then calls postsuspend hooks. Resume runs target resume hooks, unblocks deferred bios, restarts queues, and thaws the filesystem.

## Dependencies

This file includes `dm-core.h`, `dm-rq.h`, `dm-uevent.h`, and `dm-ima.h`, and it calls many DM table/target functions declared in `dm.h`. It uses block-layer APIs for bios, gendisks, queues, DAX, holder links, zone operations, persistent reservations, polling, and accounting. Zoned support integrates through functions declared in `dm.h` and implemented in `dm-zone.c`.

## Integration Points

Targets integrate through `.map`, `.end_io`, `.iterate_devices`, `.prepare_ioctl`, suspend/resume callbacks, and queue-limit fields. `dm-table.c` supplies live table lookup, queue limits, target boundaries, and device lists. `dm-zone.c` plugs into `dm_blk_dops.report_zones`, clone completion, zone reset-all emulation, and unsafe requeue detection. Userspace reaches this core through the DM ioctl interface initialized during module init.

## Risks

The main risks are lifetime and ordering bugs: live tables are protected by SRCU/RCU, mapped devices by holder counts, lower devices by table-device refcounts, and bios by clone/pending counts. Suspend/requeue interactions are subtle, especially noflush suspend, polled I/O, request-based devices, and zoned writes that cannot be safely requeued. Flush-with-data handling has a two-stage path that must preserve ordering. Queue-limit updates during table swaps can deadlock or produce incompatible limits, so request-based noflush swaps intentionally avoid some updates. Error handling must account for target ownership of bios when `DM_MAPIO_SUBMITTED` is returned.

## Test/Build Signals

Build signals are module init/exit registration and references to DM target, ioctl, kcopyd, stats, request, zoned, and DAX subsystems. Runtime signals include DM core errors for missing tables, map return bugs, queue setup failures, deferred remove behavior, and PR/ioctl forwarding failures. High-value tests include loading/removing mapped devices, table reload under suspend, bio splitting across target boundaries, flush-with-data, discard/write-zeroes fallback, NOWAIT behavior, polled I/O, zone reset-all emulation, request-based queue setup, and persistent reservation forwarding through single-target devices.
