# Research: sources/linux/fs/hfs/part_tbl.c

## Purpose
Parses old and new Macintosh partition maps to locate the selected HFS partition start and size.

## Important APIs/Data Structures
Exports `hfs_part_find()`. Defines packed local `struct new_pmap` for Apple partition map entries and `struct old_pmap`/`old_pmap_entry` for the legacy partition table. Reads signatures `HFS_OLD_PMAP_MAGIC` and `HFS_NEW_PMAP_MAGIC` and matches old `"TFS1"` or new `"Apple_HFS"` partitions.

## Control Flow
The function reads the partition-map block, switches on the signature, scans entries until it finds either the requested `part` index or the first suitable HFS partition, updates `part_start` and `part_size`, releases buffers, and returns success or an error.

## Dependencies
Uses `sb_bread512()` and mount option state from `HFS_SB(sb)->part`. Relies on HFS constants from `hfs_fs.h` and raw big-endian conversion helpers.

## Integration Points
Called by `hfs_mdb_get()` when the initial MDB probe fails, allowing filesystems embedded in Mac partition maps to be mounted.

## Risks
Old-map scanning does not stop early, so later matching entries can overwrite earlier choices. New-map scanning trusts `pmMapBlkCnt` enough to iterate block reads. Malformed partition maps can cause mount failure or wrong offset selection.

## Test/Build Signals
Signals include mounting HFS images with no partition map, old map, new Apple partition map, and explicit `part=` mount option.
