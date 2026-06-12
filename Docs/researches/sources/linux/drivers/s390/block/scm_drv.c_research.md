# Research: sources/linux/drivers/s390/block/scm_drv.c

## Purpose
`scm_drv.c` is the SCM bus driver wrapper for the s390 storage class memory block driver. It binds good SCM increments, allocates per-device block state, connects bus notifications and interrupt callbacks to the block frontend, and unregisters devices on removal.

## Important APIs/Data Structures
The file defines `scm_notify()`, `scm_probe()`, `scm_remove()`, a static `struct scm_driver scm_drv`, and public lifecycle functions `scm_drv_init()` and `scm_drv_cleanup()`. It allocates `struct scm_blk_dev` and stores it as driver data on `scmdev->dev`.

## Control Flow
The SCM block module calls `scm_drv_init()`, which registers `scm_drv` with the SCM bus. Probe logs state, rejects increments whose operational state is not good, allocates a block device object, stores it on the SCM device, and calls `scm_blk_dev_setup()`. Remove calls `scm_blk_dev_cleanup()`, clears driver data, and frees the block object.

Notifications distinguish capability changes from availability changes. `SCM_CHANGE` is logged, while `SCM_AVAIL` also calls `scm_blk_set_available()` so the block frontend can resume operation. Interrupt handling is wired directly through `.handler = scm_blk_irq`.

## Dependencies
This file depends on the s390 SCM bus and EADM definitions from `asm/eadm.h`, kernel allocation helpers, module driver registration, and the private SCM block interface in `scm_blk.h`.

## Integration Points
`scm_blk.c` owns module init/exit and calls this file's registration helpers. The SCM bus calls this file for probe/remove/notify, and the block frontend receives setup, cleanup, availability, and IRQ events through the functions declared in `scm_blk.h`.

## Risks
Probe only accepts devices already in `OP_STATE_GOOD`; if availability changes later are not delivered, a usable device may remain absent. Driver data must be set and cleared exactly around block setup/cleanup to avoid notification callbacks seeing stale pointers. Notification handling assumes `scm_blk_dev_setup()` created a valid `bdev`.

## Test/Build Signals
Build signals include SCM bus registration symbols and `scm_blk_*` definitions. Runtime validation should cover probe rejection for bad operational state, disk creation for good increments, `SCM_AVAIL` transitions, interrupt delivery to the block frontend, and clean remove after outstanding I/O has completed.
