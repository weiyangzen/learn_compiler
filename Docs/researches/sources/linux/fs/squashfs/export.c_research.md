# Research: sources/linux/fs/squashfs/export.c

## Purpose
Adds export/NFS filehandle support for SquashFS by translating inode numbers in filehandles to on-disk inode locations using the inode lookup table.

## Important APIs/Data Structures
- `squashfs_export_ops` supplies `.encode_fh`, `.fh_to_dentry`, `.fh_to_parent`, and `.get_parent`.
- `squashfs_inode_lookup()` maps inode numbers to 48-bit SquashFS inode references.
- `squashfs_read_inode_lookup_table()` reads and validates the lookup-table index at mount time.

## Control Flow
Mount code reads the lookup index when present and installs `sb->s_export_op`. Export callbacks validate filehandle type/length, look up inode locations, and call `squashfs_iget()` to obtain dentries. Parent lookup uses the parent inode number stored in `squashfs_inode_info`.

## Dependencies
Depends on exportfs, dcache helpers, `squashfs_read_metadata()`, and `squashfs_iget()`. It needs `msblk->inode_lookup_table`, `msblk->inodes`, and private inode parent fields.

## Integration Points
`super.c` calls `squashfs_read_inode_lookup_table()` and enables export ops only when the on-disk lookup table exists. `inode.c` records parent inode numbers for directory parent traversal.

## Risks
Invalid inode numbers or malformed lookup-table indexes produce errors and can disable export at mount. The table sanity checks require monotonic metadata block locations and expected table length. Parent correctness depends on inode metadata populated during `squashfs_read_inode()`.

## Test/Build Signals
Mount images with export tables and verify NFS/exportfs filehandle round trips. Corrupt lookup indexes should fail mount rather than yielding arbitrary inode locations.
