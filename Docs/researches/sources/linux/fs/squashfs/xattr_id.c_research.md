# Research: sources/linux/fs/squashfs/xattr_id.c

## Purpose
Maps per-inode xattr IDs to xattr metadata locations, sizes, and entry counts. It also reads and validates the xattr-id table at mount.

## Important APIs/Data Structures
- `squashfs_xattr_lookup()` maps an xattr id to `xattr`, `size`, and `count` outputs.
- `squashfs_read_xattr_id_table()` reads `struct squashfs_xattr_id_table` and the following index array.
- Uses `SQUASHFS_XATTR_BLOCK*` and `SQUASHFS_XATTR_BLK/OFFSET` layout macros.

## Control Flow
Mount reads the small xattr id table header, extracts the xattr table start and id count, validates count and expected index length, reads the index table, and checks monotonic compressed metadata pointers plus ordering relative to the xattr data table. Inode setup later calls lookup to read one `squashfs_xattr_id` record.

## Dependencies
Depends on `squashfs_read_table()`, `squashfs_read_metadata()`, private superblock table fields, and xattr layout structures from `squashfs_fs.h`.

## Integration Points
`super.c` calls table reading before the id table setup. `inode.c` uses lookup to populate private inode xattr metadata. `xattr.c` then reads the pointed-to xattr entries.

## Risks
The table length check assumes xattr id indexes extend to `msblk->bytes_used`, because xattr id table is expected at the end of the filesystem. Corrupt ordering or zero id count fails mount. Bad per-inode indexes fail inode creation.

## Test/Build Signals
With xattr support enabled, mount xattr-bearing images and verify inode xattr counts/sizes. Corrupt xattr id indexes should be rejected at mount.
