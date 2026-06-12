# Research: sources/linux/drivers/block/xen-blkfront.c

## Purpose
This file implements the Xen paravirtual block frontend driver exposed as `xvd*` disks in guests. It owns XenBus negotiation with the backend, request-ring setup, grant reference management, blk-mq submission/completion, capability discovery, suspend/resume recovery, and long-lived persistent-grant cleanup.

## Important APIs/Data Structures
- `struct blkfront_info`: per-disk state containing XenBus device linkage, geometry/capacity data, negotiated features, request queue, blk-mq tag set, and ring array.
- `struct blkfront_ring_info`: one ring per hardware queue, with `blkif_front_ring`, event channel/IRQ, grant pools, shadow request table, and restart callback/work item.
- `struct blk_shadow`: tracks one in-flight ring request, its Linux `struct request`, grant allocations, scatterlist, status, and sibling request id when a Linux request is split across two Xen requests.
- `struct grant`: wrapper for a grant reference plus backing page used for bounce buffers or indirect descriptor pages.
- blk-mq hooks: `blkif_queue_rq()` submits to rings, `blkif_complete_rq()` completes block requests after Xen response processing.
- Xen helpers: `xenbus_setup_ring`, `xenbus_alloc_evtchn`, `gnttab_*` reference allocation/access calls, and `blkif_interrupt()` response handling.

## Control Flow
- `blkfront_probe()` validates the Xen virtual device id, rejects unsupported HVM cases, allocates `blkfront_info`, and registers it in the global `info_list`.
- `blkback_changed()` is the XenBus state callback. When the backend reaches `InitWait`, it calls `talk_to_blkback()` to allocate shared rings, event channels, and XenStore nodes. When the backend reaches `Connected`, `blkfront_connect()` reads capacity/feature nodes, allocates the gendisk, and marks the queue live.
- `talk_to_blkback()` decides whether bounce buffering is needed, negotiates ring page order and queue count, allocates `blkfront_ring_info` state, sets up each shared ring and event channel, writes `ring-ref*`, `event-channel`, `protocol`, and `feature-persistent` to XenStore, and switches the frontend to `Initialised`.
- I/O submission enters `blkif_queue_rq()`, which chooses a ring by `queue_num`, refuses unsupported flushes if backend support was revoked, checks `RING_FULL`, and then delegates to `blkif_queue_request()`.
- `blkif_queue_rw_req()` maps block requests into direct, indirect, discard, flush, barrier, or split-extra Xen requests; it allocates grant references, populates ring segments, optionally copies into bounce buffers, stores everything in `shadow`, and pushes requests to the shared ring.
- `blkif_interrupt()` drains backend responses, updates feature bits when the backend reports `EOPNOTSUPP`, frees/reuses grants, resolves combined statuses for split requests, restarts stopped queues, and triggers late EOI.
- Recovery uses `blkfront_resume()` and `blkif_recover()`: pending bios/requests are gathered before tearing down rings, then feature negotiation and ring setup are redone and pending work is requeued.

## Dependencies
- Linux block stack: blk-mq, gendisk allocation, queue limits, discard/secure erase flags, geometry/ioctl operations.
- Xen frontend stack: XenBus, grant tables, event channels, Xen protocol headers for `blkif_request` and ABI strings.
- Memory-management helpers for bounce pages, scatterlists, per-ring shadow tables, and delayed work.

## Integration Points
- Registers as a Xen frontend driver through `xenbus_register_frontend(&blkfront_driver)`.
- Translates backend XenStore feature keys into block-queue limits and request encoding decisions.
- Exposes guest-visible disks by allocating `xvd*` gendisks through `xlvbd_alloc_gendisk()`, reserving minors, and wiring `xlvbd_block_fops`.
- Coordinates with backend persistent-grant behavior through `feature-persistent` negotiation and the global delayed `purge_persistent_grants()` sweep.

## Risks
- The file has several subtle state machines at once: XenBus state, blk-mq queue liveness, grant reuse, and split-request completion.
- Feature revocation is handled at runtime, so flush/discard behavior can degrade mid-flight and must not leave stale queue flags behind.
- Persistent grants reduce overhead but increase correctness pressure around grant ownership, bounce pages, and delayed revocation.
- Suspend/resume relies on reconstructing bios and requests from `shadow`; mistakes there risk silent request loss or duplication.

## Test/Build Signals
- Build signals include successful compilation against Xen grant/event APIs and blk-mq structures, plus correct ring-size dependent allocations.
- Runtime signals include successful XenStore negotiation to `Connected`, device-add of `xvd*`, functional read/write/discard paths, queue restart after backend pressure, and absence of `disabled for further use` or `xenbus_dev_fatal()` logs.
