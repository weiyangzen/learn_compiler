# Research: sources/linux/fs/jfs/jfs_filsys.h

## Purpose

`jfs_filsys.h` centralizes implementation-dependent JFS constants: mount flags, filesystem state bits, block/page/inode sizing, fixed aggregate layout offsets, reserved inode numbers, and directory limits.

## Important APIs/data structures

- Mount and aggregate flags include `JFS_UNICODE`, error policies, quota flags, `JFS_NOINTEGRITY`, `JFS_DISCARD`, log placement flags, `JFS_BAD_SAIT`, sparse/DASD flags, byte-swap and directory-index flags, and platform compatibility bits.
- Fundamental geometry constants define page size, physical block size, disk inode size, inode extent size, IAG size, inodes per IAG/extent/page, and max file/block sizes.
- Conversion macros include `LBOFFSET`, `LBNUMBER`, `LBLK2PBLK`, `PBLK2LBLK`, `SIZE2PN`, and `SIZE2BN`.
- Fixed disk locations include primary/secondary superblock, aggregate inode map/table, block map, and reserved aggregate bytes.
- Reserved inode numbers distinguish aggregate inodes and fileset inodes such as root and ACL inode.
- Filesystem state bits include `FM_CLEAN`, `FM_MOUNT`, `FM_DIRTY`, `FM_LOGREDO`, and `FM_EXTENDFS`.

## Control flow

This header has no executable control flow. It shapes control flow elsewhere by controlling mount feature checks, block translations, inode-map addressing, directory-index enablement, and recovery/fsck decisions.

## Dependencies

It is a low-level constants header and depends only on standard integer/kernel types supplied by includers. Other JFS files include it to interpret superblock flags, inode map geometry, and fixed on-disk addresses.

## Integration points

- `jfs_imap.h` and `jfs_imap.c` use inode geometry constants such as `INOSPERIAG`, `INOSPEREXT`, `IAG_SIZE`, and fixed aggregate inode locations.
- `jfs_dtree.h` and `jfs_dtree.c` use `JFS_NAME_MAX`, directory-index mount flags, and page sizing.
- `jfs_extent.c` uses page/block sizing and `FILESYSTEM_I`.
- Mount, superblock, recovery, and block-map code depend on the fixed offsets and state bits.

## Risks

- These values are on-disk format contracts; changing them breaks existing filesystems.
- Conversion macros assume valid block-size relationships (`PSIZE >= block size >= PBSIZE >= DISIZE`).
- Platform and compatibility flags overlap with behavior in several subsystems, so adding flags requires careful mask management.
- Fixed addresses are documented as legacy physical-block assumptions; code should prefer byte offsets where possible.

## Test/build signals

- Build signal: all users compile against one consistent set of geometry constants.
- Runtime signal: mounting existing images, reading reserved aggregate inodes, block/inode map addressing, and large-file boundary handling.
- Compatibility signal: fsck/recovery and secondary aggregate inode table handling must agree with these constants.
