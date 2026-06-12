# Research: sources/linux/drivers/md/persistent-data/dm-space-map-common.h

## Purpose
This internal header describes the shared low-level space-map disk format and function table hooks used by both metadata and disk space-map variants.

## Important APIs/data structures
`disk_index_entry` points to a bitmap block and records free-entry summaries. `disk_metadata_index` stores a fixed metadata index. `ll_disk` holds btree info, block counts, roots, function pointers, change flags, and a small `ie_cache`. `disk_sm_root` is the serialized root copied into caller metadata. `disk_bitmap_header` prefixes bitmap blocks.

## Control flow
Callers initialize or open an `ll_disk`, extend it, perform lookup/find/insert/inc/dec operations, then commit pending index changes. Function pointers select metadata-index or disk-btree-index behavior.

## Dependencies
The header depends on `dm-btree.h`, which brings in block and transaction-related types.

## Integration points
It is included by `dm-space-map-common.c`, `dm-space-map-disk.c`, and `dm-space-map-metadata.c`. The exported low-level functions are wrapped by the public `dm_space_map` interface.

## Risks
The packed on-disk structures require careful endian and alignment handling. `MAX_METADATA_BITMAPS` limits metadata space maps. The cache size and hash mask assume a power-of-two cache.

## Test/build signals
Build signals include successful compilation of all three space-map implementation files. Tests should verify root serialization size, open/create paths, cache writeback, and metadata/disk variant behavior.
