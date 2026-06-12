# Research: sources/linux/fs/hfsplus/part_tbl.c

## Purpose
Parses legacy and new-style Apple partition maps to locate an HFS/HFS+ partition inside a block device. It updates the caller's partition start and size based on the selected or first matching partition.

## Important APIs/Data Structures
Exports `hfs_part_find(struct super_block *sb, sector_t *part_start, sector_t *part_size)`. Private disk-layout structures are `struct new_pmap` for "PM" Apple partition-map entries and `struct old_pmap` for the old "TS" map with up to 42 entries. Constants define descriptor, partition-map, and MDB block locations plus magic values.

## Control Flow
`hfs_part_find()` allocates a minimum-I/O-size buffer, reads partition-map block 1 through `hfsplus_submit_bio()`, checks the signature, and dispatches to old or new parser. The old parser scans 42 fixed entries looking for nonzero start/size and FSID `"TFS1"`, honoring the optional `sbi->part` index. The new parser scans contiguous 512-byte partition entries, reading more blocks as needed when the current buffer is exhausted, and selects entries whose type begins with `Apple_HFS`, again honoring `sbi->part`.

## Dependencies
Depends on HFS+ superblock options for `part`, `hfsplus_min_io_size()` for buffer sizing, and wrapper block I/O through `hfsplus_submit_bio()`. Uses big-endian conversion for on-disk partition fields.

## Integration Points
This function is declared in `hfsplus_fs.h` through the `hfs_part_find` alias and is used by wrapper/superblock discovery code to identify the correct volume offset and sector count before the HFS+ volume header is interpreted.

## Risks
Partition indexing semantics differ by map type: old maps compare against the fixed entry index, while new maps compare against the sequential partition-entry index. The new parser trusts the on-disk map count enough to continue reading entries, so I/O errors or malformed signatures terminate discovery. All start values are added to the incoming `part_start`, so callers must initialize it correctly.

## Test/Build Signals
Runtime signals include mounting HFS+ images inside Apple partition maps, selecting a specific `part=` mount option, and returning `-ENOENT` for unsupported or missing partition-map signatures. Build signals include wrapper I/O and endian helpers resolving cleanly.
