# Research: sources/linux/drivers/mtd/sm_ftl.c

## Purpose
`sm_ftl.c` implements a SmartMedia/xD flash translation layer that exposes raw MTD media as a logical block device with SmartMedia-style LBA mapping, OOB metadata handling, ECC support, and delayed write caching.

## Important APIs/Data Structures
- `struct sm_ftl` and `struct ftl_zone` are defined in `sm_ftl.h` and store media geometry, zone maps, free-block FIFOs, cache state, timer/workqueue state, and sysfs attributes.
- OOB helpers `sm_read_lba()`, `sm_write_lba()`, and `sm_correct_sector()` decode LBA metadata and correct small-page NAND sectors.
- Low-level I/O helpers `sm_read_sector()` and `sm_write_sector()` read/write data plus OOB.
- Zone/cache helpers `sm_init_zone()`, `sm_get_zone()`, and `sm_cache_flush()` maintain logical-to-physical mapping and copy-on-write block updates.
- `sm_ftl_ops` registers blktrans callbacks for read, write, flush, release, geometry, add, and remove.

## Control Flow
Module init creates a freezable workqueue and registers blktrans driver `smblk`. When an MTD device is added, `sm_add_mtd()` detects supported SmartMedia/xD geometry from size, write size, erase size, OOB availability, and read-only state. It allocates CIS buffer, zones, one-block cache, and blktrans device state, then finds and validates the CIS before registering the block device.

Zones are initialized lazily on first access. `sm_init_zone()` scans physical blocks, builds LBA-to-physical mappings, queues erased blocks as free, skips bad blocks, and resolves collisions by checking block validity. Reads translate sector offsets to zone/block/byte offset, consult dirty cache first, then read the physical sector or return erased data. Writes cache one logical block at a time; cache flush fills unread sectors, takes a free physical block, writes the full block with OOB metadata, updates the map, and erases the old block. A timer queues delayed flush work after writes.

## Dependencies
The file depends on MTD blktrans, raw NAND SmartMedia OOB definitions from `nand/raw/sm_common.h`, software Hamming ECC helpers, kfifo, timers, workqueues, sysfs, random bytes, mutexes, and MTD OOB operations.

## Integration Points
It registers block driver `smblk` with dynamic major and `SM_FTL_PARTN_BITS`. It exposes a disk sysfs `vendor` attribute derived from the CIS. The driver uses MTD OOB semantics directly and therefore depends on lower NAND drivers preserving SmartMedia-compatible OOB layouts.

## Risks
The implementation writes whole logical blocks through a one-block cache, so flush failure or media instability can lose recently written sectors. It sets `unstable` when CIS revalidation fails and blocks further writes. Collision handling may erase one of two valid blocks sharing an LBA when recency cannot be determined. The cache invalid bitmap is an unsigned long and assumes the maximum sectors per block fit in that bitmap. Removal frees the FTL structure but not the separately allocated `mtd_blktrans_dev` in this file's visible cleanup path, so leak/regression checks matter.

## Test/Build Signals
Build tests need MTD blktrans, NAND OOB APIs, and software Hamming ECC configurations including `CONFIG_MTD_NAND_ECC_SW_HAMMING_SMC`. Runtime tests should cover 1/2/4/8/16+ MiB geometry detection, CIS discovery, zone lazy init, read of unmapped sectors, write and delayed flush, release flush, no-free-block behavior, bad-block marking, read-only ROM media, and media removal/instability.
