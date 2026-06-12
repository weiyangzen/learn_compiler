# Research: sources/linux/drivers/s390/block/scm_blk.c

## Purpose
`scm_blk.c` is the blk-mq block frontend for s390 storage class memory increments. It converts Linux block requests into EADM asynchronous operation blocks, manages request/AIDAW pools, handles completion interrupts, retries recoverable errors, and registers SCM devices as `scmblk*` disks.

## Important APIs/Data Structures
The external APIs are `scm_blk_dev_setup()`, `scm_blk_dev_cleanup()`, `scm_blk_set_available()`, `scm_blk_irq()`, and `scm_aidaw_fetch()`. Core state is split between `struct scm_blk_dev` and `struct scm_request` from `scm_blk.h`. Local global state includes `inactive_requests`, `aidaw_pool`, `list_lock`, `scm_major`, `nr_requests`, `nr_requests_per_io`, and `nr_devices`.

Request handling is exposed to the block layer through `scm_mq_ops`, with `scm_blk_request()` as the queue_rq path and hctx init/exit helpers.

## Control Flow
Module init validates request parameters, registers debug support and a block major, allocates request and AIDAW pools, and registers the SCM bus driver via `scm_drv_init()`. `scm_blk_dev_setup()` initializes per-device locks/lists, blk-mq tag set, queue, disk capacity, and read-only state based on SCM attributes. `scm_blk_request()` maps incoming requests into one or more EADM requests, starts I/O, or requeues when no request resources are available.

Interrupts enter `scm_blk_irq()`, which records completion status and schedules request completion. Completion either ends block requests, retries selected errors, or logs failures. Cleanup unregisters the disk, frees queue/tag-set state, and returns global resources at module exit.

## Dependencies
This file depends on blk-mq, mempool, s390 EADM/AOB/AIDAW interfaces from `asm/eadm.h`, debug feature support, spinlocks, atomics, and the SCM bus driver glue in `scm_drv.c`.

## Integration Points
`scm_drv.c` calls `scm_blk_dev_setup()` and `scm_blk_dev_cleanup()` from SCM bus probe/remove and routes device interrupts to `scm_blk_irq()`. The Linux block layer submits filesystem and raw block I/O through the registered blk-mq queue.

## Risks
The driver has bounded global request resources; starvation or incorrect requeueing can stall I/O. EADM request construction must respect AIDAW capacity and request splitting. Completion can happen asynchronously and races with cleanup unless locks and queue quiescing are correct. Error retry policy must avoid infinite retry loops while preserving transient failure recovery.

## Test/Build Signals
Build signals include EADM, blk-mq, and SCM bus symbols. Runtime checks include disk creation for good SCM increments, correct capacity and read-only state, successful read/write I/O, resource exhaustion requeue behavior, injected interrupt error logging and retries, and clean module unload after active I/O drains.
