# Research: sources/linux/fs/squashfs/squashfs_fs.h

## Purpose
Defines the SquashFS on-disk format constants, layout macros, compression IDs, and packed disk structures used by the implementation.

## Important APIs/Data Structures
- Constants define metadata size, maximum block/file/name sizes, invalid markers, filesystem flags, inode types, xattr types, and compression IDs.
- Macros decode compressed block lengths, inode references, fragment/id/lookup/xattr table offsets, and index sizes.
- `squashfs_block_size()` validates high bits and returns host-endian block size.
- Disk structures include superblock, inode variants, directory records, fragment entries, lookup/xattr records, and `union squashfs_inode`.
- `struct meta_index` and `struct meta_entry` support the in-memory large-file index cache.

## Control Flow
Inline and macro logic is used throughout parsing paths to translate compact on-disk fields into table block indexes, offsets, and size values. No standalone runtime loop exists in the header.

## Dependencies
Depends on little-endian integer types and Linux errno definitions available to including files. Kconfig controls `SQUASHFS_CACHED_FRAGMENTS` and device block size.

## Integration Points
Every parser in the listed SquashFS files relies on this header for layout. `super.c` validates the superblock against version and size constants; `inode.c`, `dir.c`, `namei.c`, `file.c`, `id.c`, `fragment.c`, `export.c`, and xattr files parse records defined here.

## Risks
Any change to structure layout or macros affects on-disk compatibility. The compressed-size macros encode inverted flag semantics, so misuse can invert compressed/uncompressed interpretation. Integer calculations for table sizes and offsets must avoid overflow and match mount-time sanity checks.

## Test/Build Signals
Build catches structure name drift, but compatibility requires mounting known-good SquashFS 4.0 images across all inode and table types. Corrupt-image tests should exercise every size macro and invalid marker path.
