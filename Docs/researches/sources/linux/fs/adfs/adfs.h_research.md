# Research: sources/linux/fs/adfs/adfs.h

## Purpose
Central private header for the ADFS filesystem implementation.

## Important APIs/data structures
Defines constants, mount option flags, ADFS inode/superblock private structures, `struct adfs_dir`, `struct object_info`, `struct adfs_dir_ops`, `struct adfs_discmap`, prototypes for inode/map/dir/file helpers, and inline helpers such as `__adfs_block_map`, `adfs_map_discrecord`, and `adfs_disc_size`.

## Control flow
The header has no standalone flow, but its directory operation vector abstracts different on-disk directory formats. Inline block mapping converts an indirect address and block offset into a physical block through the filesystem map.

## Dependencies
Depends on Linux buffer heads, VFS inode/superblock/statfs/writeback types, endian helpers, and ADFS on-disk structures from included code.

## Integration points
Included by all ADFS source files to share superblock state, object metadata, directory format operations, map access, and file/inode operation declarations.

## Risks
Packed/on-disk structure interpretation and endian conversion must remain correct. Operation-table callbacks are format-specific; missing methods must be checked by callers, especially write methods under `CONFIG_ADFS_FS_RW`.

## Test/build signals
Build signal is all ADFS sources compiling against this shared contract; runtime signals are correct directory format dispatch and block mapping.
