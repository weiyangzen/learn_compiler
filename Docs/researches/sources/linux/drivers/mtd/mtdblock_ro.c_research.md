# Research: sources/linux/drivers/mtd/mtdblock_ro.c

## Purpose
This file provides a simple `mtdblock` translation driver variant intended to be read-only except where the underlying MTD is RAM-like and directly writeable. It avoids eraseblock caching and maps each block request to a direct 512-byte MTD read or write.

## Important APIs/Data Structures
The key callbacks are `mtdblock_readsect()`, `mtdblock_writesect()`, `mtdblock_add_mtd()`, and `mtdblock_remove_dev()`. `mtdblock_tr` is the `mtd_blktrans_ops` structure using major `MTD_BLOCK_MAJOR`, 512-byte block size, and no partition minors.

## Control Flow
On each MTD add notification, `mtdblock_add_mtd()` allocates `mtd_blktrans_dev`, fills MTD pointer, device number, size, translation ops pointer, and forces `readonly = 1`. It emits a NAND warning and registers the block device through `add_mtd_blktrans_dev()`. Sector reads call `mtd_read()` at `block * 512` and treat corrected bitflips as success. Sector writes call `mtd_write()` directly, but the disk is still marked read-only by default. Removal calls `del_mtd_blktrans_dev()`.

## Dependencies
The file depends on the shared MTD block translation layer and core MTD read/write APIs. It is mutually constrained by Kconfig so it is used when the full writable `MTD_BLOCK` driver is not built in.

## Integration Points
It registers the same block-device name and major as `mtdblock.c`, but through a simpler implementation. The shared block bridge handles open, request queueing, and device lifetime.

## Risks
Because the disk is marked read-only, the write callback usually should not be reachable from normal writes, but the callback exists and does no erase handling. Any writable use on real flash would be unsafe unless the MTD type does not require erase-before-write. NAND use is discouraged for the same reasons as the full block driver.

## Test/Build Signals
The object is selected by `CONFIG_MTD_BLOCK_RO`. Tests should verify read-only disk flags, direct 512-byte reads, no cache allocation, and clean device add/remove through the block translation layer.
