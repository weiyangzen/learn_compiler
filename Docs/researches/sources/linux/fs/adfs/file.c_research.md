# Research: sources/linux/fs/adfs/file.c

## Purpose
Registers VFS operations for regular ADFS files. The file mostly delegates I/O and mapping behavior to generic helpers, while attribute changes are handled by ADFS inode code.

## Important APIs/data structures
- `adfs_file_operations` provides `.llseek`, `.read_iter`, `.write_iter`, `.mmap_prepare`, `.fsync`, and `.splice_read`.
- `adfs_file_inode_operations` exposes `.setattr = adfs_setattr`.

## Control flow
There is no local algorithmic flow. Regular file system calls enter generic file helpers, which call the inode mapping operations installed in `adfs_iget()` from `inode.c`; metadata updates enter `adfs_setattr()`.

## Dependencies
Depends on generic VFS helpers such as `generic_file_read_iter`, `generic_file_write_iter`, `generic_file_mmap_prepare`, `filemap_splice_read`, and `simple_fsync`, plus `adfs_setattr()`.

## Integration points
`adfs_iget()` assigns these operations to regular file inodes. The address-space operations in `inode.c` provide the block mapping layer that generic read/write helpers eventually use.

## Risks
The generic write path is exposed even though ADFS block allocation in `adfs_get_block()` returns `-EIO` for creating blocks. Existing file overwrite and metadata update paths need careful distinction from true file growth.

## Test/build signals
Builds with `CONFIG_ADFS_FS`. Runtime signals include successful generic read/splice/mmap of regular files and predictable failure behavior for unsupported allocation/growth cases.
