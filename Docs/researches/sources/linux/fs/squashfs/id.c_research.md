# Research: sources/linux/fs/squashfs/id.c

## Purpose
Maps compact on-disk uid/gid indexes to real 32-bit user and group IDs. SquashFS stores ids in a compressed lookup table with an in-memory index.

## Important APIs/Data Structures
- `squashfs_get_id()` converts an index into an id using `msblk->id_table`.
- `squashfs_read_id_index_table()` reads and validates the id table index at mount.
- Uses `SQUASHFS_ID_BLOCK*` macros from `squashfs_fs.h`.

## Control Flow
Mount validates expected table length and monotonic metadata block pointers, then caches the id index. Inode creation calls `squashfs_get_id()` for uid and gid; it computes metadata block/offset, reads one little-endian 32-bit id, and returns it as host-endian.

## Dependencies
Depends on metadata and table reads from `cache.c`, private superblock state, and on-disk table layout macros.

## Integration Points
`super.c` always reads the id index table after xattr handling. `inode.c` cannot initialize inode ownership unless this mapping works.

## Risks
`no_ids == 0`, length mismatch, non-monotonic index entries, or out-of-range uid/gid indexes fail mount or inode creation. Bad ids can make otherwise readable inodes fail to instantiate.

## Test/Build Signals
Mount images with multiple uid/gid entries and verify ownership from `stat`. Corrupt id-table lengths or index pointers should be rejected at mount.
