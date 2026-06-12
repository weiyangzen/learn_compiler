# Research: sources/linux/fs/erofs/inode.c

## Purpose
This file reads EROFS on-disk inodes, initializes VFS inode state and operations, handles fast symlinks, inode cache lookup, getattr, ioctl for volume labels, and generic inode operation tables.

## Important APIs/Data Structures
Important functions include `erofs_iget`, `erofs_read_inode`, `erofs_fill_inode`, `erofs_getattr`, `erofs_ioctl`, and `erofs_compat_ioctl`. It uses `struct erofs_inode`, compact and extended on-disk inode layouts, chunk and compression fields, xattr helpers, and operation tables `erofs_generic_iops`, `erofs_symlink_iops`, and `erofs_fast_symlink_iops`.

## Control Flow
`erofs_iget` uses `iget5_locked` with NID-aware equality and setup callbacks. On a new inode, `erofs_fill_inode` calls `erofs_read_inode`, which reads the metadata block, validates format and datalayout, parses compact or extended inode fields, converts ownership, link count, time, size, device numbers, xattr size, data start or chunk metadata, compression block counts, ACL hints, and DAX eligibility. It then assigns operations based on inode type, installs mapping aops through `erofs_get_aops`, and optionally enables page-cache sharing. Getattr reports immutable and compressed attributes plus direct-IO alignment where valid. Ioctl supports `FS_IOC_GETFSLABEL`.

## Dependencies
The file depends on EROFS metadata reads, on-disk structures, xattr/ACL helpers, page-cache sharing helpers, DAX mount options, VFS inode cache, generic attribute filling, and ioctl usercopy.

## Integration Points
Directory lookup calls `erofs_iget` for target NIDs. Superblock mount calls it for root and special inodes. Data IO selection depends on fields populated here, especially datalayout, chunk format, start block, compression algorithms, and DAX flags.

## Risks
Parsing must handle compact inodes, extended inodes crossing block boundaries, metabox NIDs, 48-bit block fields, inline symlink validation, chunk formats, and compressed-inode feature availability. Incorrect aops selection can route compressed, fscache, fileio, or page-shared inodes to the wrong IO path.

## Test/Build Signals
Tests should mount images with compact and extended inodes, fast and page symlinks, chunk-based files, compressed files with and without zip support, DAX-eligible files, special files, invalid i_format/datalayout, ioctl volume label reads, and statx compressed/immutable/dio alignment results.
