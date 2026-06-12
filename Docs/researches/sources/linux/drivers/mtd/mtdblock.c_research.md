# Research: sources/linux/drivers/mtd/mtdblock.c

## Purpose
This file provides the writable `mtdblock` translation driver. It exposes each eligible MTD as a 512-byte-sector block device and adds an eraseblock-sized cache so partial sector writes can be turned into flash erase/write cycles safely enough for simple use.

## Important APIs/Data Structures
`struct mtdblk_dev` embeds `mtd_blktrans_dev` and adds open count, cache mutex, cache buffer, cached eraseblock offset/size, and cache state. Important helpers are `erase_write()`, `write_cached_data()`, `do_cached_write()`, and `do_cached_read()`. `mtdblock_tr` supplies the `mtd_blktrans_ops` registered via `module_mtd_blktrans()`.

## Control Flow
`mtdblock_add_mtd()` allocates a device for every MTD, sets size to `mtd->size >> 9`, marks read-only if the MTD is not writeable, and calls `add_mtd_blktrans_dev()`. Open initializes the eraseblock cache and warns for NAND users. Reads check the dirty/clean cache first, then call `mtd_read()`. Writes allocate cache storage lazily, perform whole-eraseblock writes directly, and perform partial writes by reading the eraseblock into cache, modifying it, and delaying erase/write until a different block or flush/release. Flush and release write dirty cache data and sync the MTD.

## Dependencies
The file depends on `mtd_blkdevs.c` for block-device creation and request routing, and on MTD core APIs for read, write, erase, sync, and bitflip handling. It uses `vmalloc()` for eraseblock-sized cache buffers.

## Integration Points
The registered `mtdblock` translation ops are called by the shared block bridge. Every MTD add event can create a matching `/dev/mtdblockN` disk. MTD removal calls back into `mtdblock_remove_dev()`, which delegates to `del_mtd_blktrans_dev()`.

## Risks
The writeback cache is not coherent with other MTD users; comments intentionally empty the cache after writeback because external modifications are not tracked. It is inappropriate for NAND reliability and warns users to prefer UBI block devices. Dirty data can be lost on sudden power loss before flush/release. Partial write failures can leave erased blocks without restored data.

## Test/Build Signals
The object is selected by `CONFIG_MTD_BLOCK`. Tests should exercise full-sector and partial-eraseblock writes, dirty-cache flush on release, read-after-write from cache, read-only MTD handling, and NAND warning behavior.
