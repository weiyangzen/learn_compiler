# Research: sources/linux/drivers/s390/block/scm_blk.h

## Purpose
`scm_blk.h` defines the private interface between the SCM bus driver and the SCM block frontend. It describes per-device block state, in-flight SCM request state, exported setup/teardown/completion functions, and debug logging helpers.

## Important APIs/Data Structures
`struct scm_blk_dev` owns the request queue, gendisk, blk-mq tag set, backing `struct scm_device`, spinlock, queued request counter, operational/write-prohibited state, and finished request list. `struct scm_request` ties an SCM block device to AIDAW state, the original block requests, an asynchronous operation block, list linkage, retry count, and completion error.

The header declares `scm_blk_dev_setup()`, `scm_blk_dev_cleanup()`, `scm_blk_set_available()`, `scm_blk_irq()`, `scm_aidaw_fetch()`, `scm_drv_init()`, and `scm_drv_cleanup()`. `SCM_LOG`, `SCM_LOG_HEX()`, and `SCM_LOG_STATE()` wrap s390 debug feature logging.

## Control Flow
The header has no standalone runtime flow. Its contract supports this sequence: SCM bus probe allocates `struct scm_blk_dev`, block setup publishes a disk, EADM interrupts call `scm_blk_irq()`, availability notifications call `scm_blk_set_available()`, and remove calls block cleanup.

## Dependencies
It depends on Linux block, blk-mq, list, spinlock, interrupt types, and s390 debug/EADM types. The declarations are consumed by both `scm_blk.c` and `scm_drv.c`.

## Integration Points
`scm_drv.c` uses the driver lifecycle prototypes and debug helpers, while `scm_blk.c` provides their definitions and uses the structures as its internal block-layer state. The SCM bus infrastructure supplies `struct scm_device` and event/completion callbacks.

## Risks
The struct layout is private but shared across files; changing state fields without updating both users can break probe, completion, or cleanup. Debug helpers assume `scm_debug` has been registered before use. Queue-state enum values must stay aligned with write-permission and availability handling in the block frontend.

## Test/Build Signals
Build validation requires both SCM source files to include the header cleanly. Runtime signals include correct debug records during probe/notify/IRQ, stable block device state transitions, and successful cleanup without stale finished-request entries.
