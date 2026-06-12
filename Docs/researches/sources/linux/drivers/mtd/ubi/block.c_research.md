# Research: sources/linux/drivers/mtd/ubi/block.c

## Purpose
This file implements read-only block devices layered over UBI volumes. It provides module parameter parsing for early ubiblock creation, runtime create/remove/resize operations, block-mq request handling, and UBI volume notifier integration.

## Important APIs/data structures
`struct ubiblock_param` stores `block=` parameter matches by path, UBI number, volume ID, or volume name. `struct ubiblock` stores UBI volume identity, descriptor, refcount, LEB size, gendisk, queue, mutex, list node, and blk-mq tag set. Public UBI-facing APIs are `ubiblock_create()`, `ubiblock_remove()`, `ubiblock_init()`, and `ubiblock_exit()`.

## Control flow
`ubiblock_set_param()` parses boot/module `block=` strings. `ubiblock_init()` registers a dynamic block major and UBI volume notifier. On volume add, parameters are matched and `ubiblock_create()` allocates a device, initializes blk-mq, allocates a disk/minor, sets capacity from `used_bytes`, and publishes the disk. Opens reject write mode and open the UBI volume read-only. `ubiblock_queue_rq()` accepts only reads; `ubiblock_read()` maps sector offsets to LEB/offset pairs and splits reads at LEB boundaries using `ubi_read_sg()`. Notifier events remove or resize block devices.

## Dependencies
The file depends on UBI volume APIs, UBI scatter-gather reads, Linux block layer and blk-mq, IDR minor allocation, mutex/list primitives, and module parameter infrastructure.

## Integration points
`CONFIG_MTD_UBI_BLOCK` includes this file in `ubi.o`. Users can create devices via the `ubi.block=` parameter or UBI ioctls elsewhere in UBI. The notifier connects ubiblock lifetime to UBI volume add/remove/resize/update events.

## Risks
The device is read-only; write opens and non-read requests fail. Capacity truncates non-512-byte-aligned trailing bytes, warning more strongly for dynamic volumes. Removal fails with `-EBUSY` while open, so notifier removal can leave a device until users close it. Request splitting depends on correct LEB size and scatterlist limits.

## Test/build signals
Build requires `CONFIG_BLOCK` and UBI block enabled. Runtime success logs `created from ubiX:Y(name)`, exposes `/dev/ubiblockX_Y`, serves read requests, resizes on volume changes, and logs `released` on removal. Errors include invalid `block=` parameters, duplicate devices, too-large capacities, open write attempts returning `-EROFS`, and read failures propagated as block status.
