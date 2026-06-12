# Research: sources/linux/drivers/mtd/rfd_ftl.c

## Purpose
`rfd_ftl.c` implements a block translation driver for Resident Flash Disk (RFD), the flash translation layer used by General Software's Embedded BIOS. It exposes RFD-formatted NOR/RAM MTD devices as 512-byte-sector block devices.

## Important APIs/Data Structures
- `struct block` tracks per-erase-unit state, free/used sectors, erase count, and byte offset.
- `struct partition` embeds `struct mtd_blktrans_dev` and holds geometry, sector map, header cache, and block metadata.
- RFD header values include `RFD_MAGIC`, `SECTOR_DELETED`, `SECTOR_ZERO`, and `SECTOR_FREE`.
- `scan_header()` builds the in-memory sector map from erase-unit headers.
- `rfd_ftl_tr` registers the blktrans operations: read, write, discard, geometry, add, and remove.

## Control Flow
On MTD add, the driver accepts only NOR flash or RAM devices with 32-bit-sized media. It chooses the configured `block_size` or the MTD erase size, scans every erase unit header, and builds a logical-sector-to-physical-address map. Valid RFD blocks are recognized by magic; free sectors and duplicate/out-of-range entries update block state and error status.

Reads consult `sector_map`, returning zeros for unmapped sectors. Writes place nonzero sectors into a free slot in the current writable block, update the header map, update `sector_map`, and mark the old sector deleted. All-zero writes are represented by removing the mapping. When no writable block exists, reclaim chooses a low-cost block, moves live contents elsewhere, and erases the reclaimed block. Discard marks existing mappings deleted and clears them.

## Dependencies
The file depends on the MTD blktrans framework, MTD read/write/erase/sync APIs, vmalloc for the sector map, jiffies for free-block start selection, and HD geometry structures.

## Integration Points
`module_mtd_blktrans(rfd_ftl_tr)` registers block driver name `rfd` with major 256, 512-byte sectors, and four partition bits. It participates in the MTD block translation layer, not the MTD partition parser layer.

## Risks
The code uses a reserved erase unit as a safety buffer; if none is found, the device is made read-only or write-protected by failure. Error detection during scanning can set the translated device read-only. Reclaim has complex recursive write behavior guarded by `is_reclaiming`; changes here risk data loss. The source contains a duplicated `goto err;` in the no-space path, so warning-level cleanup and build verification are useful for this snapshot.

## Test/Build Signals
Build tests should compile `rfd_ftl.c` with MTD blktrans enabled. Runtime tests should cover valid RFD magic scanning, no magic, duplicate sector entries, all-zero writes, discard, reclaim under full media, erase failures, read-only MTD input, and module parameter `block_size`.
