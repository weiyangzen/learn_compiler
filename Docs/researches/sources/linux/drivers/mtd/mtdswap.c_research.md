# Research: sources/linux/drivers/mtd/mtdswap.c

## Purpose

This file implements an MTD block-translation driver intended for swap use. It maps logical swap pages onto physical MTD pages, performs garbage collection and wear leveling across eraseblocks, stores erase-count markers in OOB, and exposes a block device through the MTD blktrans layer.

## Important APIs/Data Structures

- `struct mtdswap_dev` holds all device state: logical-to-physical `page_data`, reverse `revmap`, eraseblock metadata, red-black tree buckets, counters, current write block, and temporary page/OOB buffers.
- `struct swap_eb` tracks per-eraseblock flags, active page count, erase count, and RB-tree membership.
- Tree classes `MTDSWAP_CLEAN`, `USED`, `LOWFRAG`, `HIFRAG`, `DIRTY`, `BITFLIP`, and `FAILING` organize GC candidates by active data and health.
- `struct mtdswap_oobdata` stores clean/dirty magic and erase count in OOB.
- `mtdswap_ops` exposes blktrans callbacks: `readsect`, `writesect`, `discard`, `flush`, `background`, `add_mtd`, and `remove_dev`.

## Control Flow

- `module_mtd_blktrans(mtdswap_ops)` registers the driver. `mtdswap_add_mtd` filters MTD devices against the `partitions` module parameter, validates erase/write/OOB geometry, computes usable and spare eraseblocks, allocates state, scans eraseblock markers, registers the block device, and adds debugfs stats.
- Writes invalidate any previous physical mapping for the logical page, trigger foreground GC if free pages are low, allocate the next free physical block from a clean eraseblock, write one page, and update `page_data` plus `revmap`.
- Reads translate the logical page through `page_data`, synthesize zeros for undefined pages, retry MTD reads, and move bitflip/read-error blocks into the `BITFLIP` or `FAILING` trees.
- Discards remove mappings and decrement the owning eraseblock active count, making blocks better GC candidates.
- GC picks an eraseblock from failing, bitflip, dirty, high-fragmentation, low-fragmentation, or wear-leveling trees, moves still-live pages elsewhere, erases the block, writes a clean marker, and returns it to the clean pool.
- Background GC loops until no more useful candidates exist or the blktrans layer asks it to stop.

## Dependencies

- Uses MTD data, OOB, bad-block, erase, and sync APIs including `mtd_read`, `mtd_write`, `mtd_read_oob`, `mtd_write_oob`, `mtd_erase`, `mtd_block_isbad`, and `mtd_block_markbad`.
- Depends on the MTD blktrans framework from `<linux/mtd/blktrans.h>`.
- Uses Linux RB trees, debugfs/seq_file, vmalloc, swap header structures, and block-device locking through `mtd_blktrans_dev`.

## Integration Points

- Users select target partitions with the `partitions=` module parameter; no device is enabled by default.
- The optional `header` parameter makes sector zero a synthesized `SWAPSPACE2` header, allowing use without writing a real swap header to flash.
- Debugfs creates `mtdswap_stats` below the MTD debugfs directory when debugfs is enabled.
- The block layer sees a PAGE_SIZE-sector blktrans device whose capacity excludes spare eraseblocks and bad blocks.

## Risks

- Swap on raw flash is write-heavy; the driver relies on correct GC and spare eraseblock accounting to avoid write exhaustion.
- Power-cut recovery depends on OOB clean/dirty markers and median erase-count reconstruction for no-magic blocks.
- Bad-block handling reduces `spare_eblks`; once it falls below `MIN_SPARE_EBLOCKS`, reads and writes can fail with `-ENOSPC`.
- Mapping arrays scale with partition size and are limited by `BLOCK_MAX`.
- The source snapshot contains duplicated or malformed lines in several functions, including RB insertion/fragmentation selection and debugfs handling, which are strong build-risk signals for this copy.

## Test/Build Signals

- Build signal: `mtdswap_ops` must compile against blktrans, debugfs, and MTD OOB APIs; the visible duplicate/malformed lines should be checked by a targeted compile.
- Attach signal: loading with `partitions=<n>` should log enabled swap size, spare count, and bad-block count.
- Runtime signal: `mtdswap_stats` should show tree counts, erase-count ranges, current write block, sector I/O counters, and mapped page count.
- Behavioral signal: swap activation, page reads/writes, discard, bitflip injection, bad-block injection, and power-cut marker recovery exercise the main state machines.
