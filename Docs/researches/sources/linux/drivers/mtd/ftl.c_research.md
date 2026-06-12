# Research: sources/linux/drivers/mtd/ftl.c

## Purpose
This block translation driver implements the PCMCIA Flash Translation Layer format on top of raw MTD devices. It presents 512-byte logical sectors through the MTD blktrans framework while managing erase units, block allocation maps, transfer units, reclamation, and discard.

## Important APIs/Data Structures
- `partition_t` contains the blktrans device, FTL header, virtual block map, erase-unit metadata, transfer-unit metadata, BAM cache, and allocation counters.
- Header/map setup: `scan_header()` and `build_maps()`.
- Transfer/reclaim helpers: `erase_xfer()`, `prepare_xfer()`, `copy_erase_unit()`, `reclaim_block()`, and `find_free()`.
- Data operations: `ftl_read()`, `ftl_write()`, `set_bam_entry()`, and `ftl_discardsect()`.
- Blktrans hooks: `ftl_readsect()`, `ftl_writesect()`, `ftl_getgeo()`, `ftl_add_mtd()`, and `ftl_remove_dev()`.

## Control Flow
When an MTD appears, `ftl_add_mtd()` allocates a partition, scans the first megabyte for an `FTL100` header, validates erase geometry, builds physical erase-unit and logical-sector maps, then registers a blktrans device. Reads resolve sectors through `VirtualBlockMap`, returning zeros for unmapped sectors. Writes ensure enough free blocks by reclaiming, find a free BAM entry, mark it replacement/control, write the sector data, delete the old mapping, then commit the new logical mapping. Reclaim chooses a prepared transfer unit, copies live data from a selected erase unit into it, swaps metadata, and erases the old unit for reuse.

## Dependencies
- MTD core erase/read/write/sync APIs.
- MTD blktrans framework and block geometry interfaces.
- FTL on-flash structures/macros from `linux/mtd/ftl.h`.
- vmalloc for the logical block map and normal heap allocations for metadata/cache.

## Integration Points
- Registers an blktrans driver named `"ftl"` with major `44`, block size `512`, and `PART_BITS` partitioning.
- Automatically scans every added MTD for the FTL signature.
- Provides discard support by marking old sector mappings deleted in the BAM.

## Risks
- The file documents patent/licensing limitations for non-PCMCIA use.
- Many format errors return generic `-1` rather than specific errno values.
- Reclamation and BAM updates are complex and can corrupt media if interrupted between staged writes.
- `shuffle_freq` is used in a modulo expression; setting it to zero would be unsafe.
- Wear leveling and transfer-unit choice are heuristic and legacy.

## Test/Build Signals
- Successful scan/build registers a blktrans disk sized from `FormattedSize`.
- Missing headers, corrupt headers, erase-size mismatch, or inconsistent erase-unit counts prevent registration.
- Runtime warnings identify BAM read/write failures, no free blocks, reclaim failure, and MTD I/O errors.
