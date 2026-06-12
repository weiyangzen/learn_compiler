# Research: sources/linux/drivers/mmc/core/block.c

## Purpose
Implements the MMC block device driver. It registers `mmcblk` disks for MMC/SD cards, handles block-layer requests, dispatches MMC ioctls, manages eMMC physical partitions and RPMB character devices, implements flush/discard/secure discard, and coordinates recovery for legacy, CQE, and high-speed queue paths.

## Important APIs/Data Structures
- `struct mmc_blk_data` represents one block area and owns the `gendisk`, `mmc_queue`, partition/RPMB lists, flags, partition state, and debugfs dentries.
- `struct mmc_rpmb_data` represents an RPMB character device and routes RPMB frames through MMC ioctl-style commands.
- `mmc_driver mmc_driver` registers probe/remove/shutdown callbacks on the MMC bus.
- `mmc_blk_mq_issue_rq()`, `mmc_blk_mq_complete()`, `mmc_blk_mq_recovery()`, and `mmc_blk_cqe_recovery()` are the queue-facing entry points declared in `block.h`.
- `mmc_bdops` and `mmc_rpmb_fileops` expose block-device and RPMB chardev operations.

## Control Flow
`mmc_blk_init()` registers the RPMB bus, reserves chardev numbers, registers the MMC block major, and registers the MMC driver. On card probe, `mmc_blk_probe()` applies fixups, creates a completion workqueue, allocates the main disk, creates enabled eMMC boot/general/RPMB partitions, adds debugfs entries, enables runtime PM, and registers RPMB devices. Request dispatch handles driver operations, erase/trim/discard/flush, CQE requests, and normal read/write requests. Read/write preparation builds `mmc_request` structures, applies reliable-write and crypto metadata, chooses CMD23/stop handling, waits for busy status, and performs recovery/reset on errors. Removal tears down debugfs, partitions, RPMB devices, runtime PM, queues, disks, and the completion workqueue.

## Dependencies
Uses the block layer and blk-mq, MMC core request APIs, queue helpers from `queue.c`, card/core/host private headers, MMC/SD operation helpers, runtime PM, debugfs, IDA, cdev/device APIs, RPMB core, user-copy/ioctl APIs, and inline crypto hooks.

## Integration Points
Registered on the MMC bus with modalias `mmc:block`, which `bus.c` emits for non-SDIO cards. It is selected by `CONFIG_MMC_BLOCK` and built with `queue.o`. Userspace integrates through `/dev/mmcblk*`, boot/general partition block devices, RPMB chardevs, block ioctls, and debugfs status/ext_csd files.

## Risks
This file coordinates many state machines: partition switching, command queue enablement, runtime PM, block request completion, RPMB sequencing, and reset recovery. Incorrect partition-cache updates can send I/O to the wrong eMMC area. RPMB requests require strict frame sizing and reliable-write ordering. Recovery loops must avoid completing requests twice or leaving queues frozen. The source copy also shows suspicious formatting/copy issues in some displayed snippets, so syntax/build validation is especially important.

## Test/Build Signals
Build should produce `mmc_block` from `block.o` and `queue.o` and resolve symbols from MMC core, RPMB, and blk-mq. Runtime signals include creation/removal of `mmcblkN` disks, partition devices, RPMB chardev registration, successful reads/writes, ioctl command and multi-command paths, discard/secure discard/flush behavior, suspend/resume queue quiescing, CQE recovery under injected errors, and debugfs `status`/`ext_csd` reads.
