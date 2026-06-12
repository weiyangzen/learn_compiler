# Research: sources/linux/fs/adfs/map.c

## Purpose
Reads, validates, scans, and queries the ADFS free-space/object map. It converts ADFS fragment IDs plus sector offsets into physical sectors and supplies free-space statistics.

## Important APIs/data structures
- `GET_FRAG_ID()` extracts unaligned variable-width fragment IDs from zone bitstreams.
- `struct adfs_discmap` entries hold a zone buffer, start block, and usable bit range.
- `adfs_map_lookup()` maps a fragment id/offset to a sector.
- `adfs_map_statfs()` reports total blocks/files/free blocks.
- `adfs_read_map()` and `adfs_free_map()` manage map buffer lifetime.

## Control flow
`adfs_read_map()` derives map geometry from the disc record, lays out all zones, reads zone blocks from the middle of the disc, validates zone and cross checksums, and returns the map array. `adfs_map_lookup()` selects the starting zone, converts sector offset to map-bit offset, scans zones under `adfs_map_lock`, and translates the found map bit back to a sector. Free-space reporting scans each zone's linked list of free fragments and scales map bits to blocks.

## Dependencies
Depends on ADFS disc-record helpers/macros, buffer-head reads, little-endian bit scanning, `find_next_bit_le()`, `signed_asl()`, and superblock fields initialized during mount.

## Integration points
`super.c` calls `adfs_read_map()` while probing a valid disc record and frees it from `adfs_put_super()`. `inode.c` ultimately depends on map lookup through block mapping helpers, and `statfs` calls `adfs_map_statfs()`.

## Risks
Fragment parsing is sensitive to id length, free-link encoding, and zone boundary math. Corrupt maps can produce oversized/undersized fragment diagnostics and failed lookups. The lock is read-only today, but comments imply future map mutation would need careful synchronization and checksum maintenance.

## Test/build signals
Builds with `CONFIG_ADFS_FS`. Runtime signals include successful mount of multi-zone and single-zone images, correct `statfs` free-space counts, successful reads from fragmented files, and rejection of images with bad zone or cross checksums.
