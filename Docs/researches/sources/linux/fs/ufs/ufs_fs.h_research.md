# Research: sources/linux/fs/ufs/ufs_fs.h

## Purpose
This header describes UFS on-disk constants, typed filesystem integers, geometry macros, directory-entry layout, superblock/cylinder/inode structures, and derived private geometry used by the Linux UFS implementation.

## Important APIs/Data Structures
Important constants include UFS magic values, superblock search offsets, clean-state values, flavor-dependent encoding flags, block/fragment limits, inode addressing constants, maximum name/link sizes, and directory record sizing via `UFS_DIR_REC_LEN()`.

Core structures include `struct ufs_dir_entry`, `struct ufs_csum`, `struct ufs2_csum_total`, `struct ufs_csum_core`, `struct ufs_cylinder_group`, `struct ufs_old_cylinder_group`, `struct ufs_inode`, `struct ufs2_inode`, `struct ufs_buffer_head`, `struct ufs_cg_private_info`, `struct ufs_sb_private_info`, and the split superblock views `ufs_super_block_first`, `ufs_super_block_second`, and `ufs_super_block_third`.

## Control Flow
This file primarily provides macro calculations. Cylinder group macros compute group bases and offsets for superblock, cylinder, inode, and data areas. Inode macros compute cylinder group, offset, filesystem block address, and block offset from an inode number. Block/fragment macros convert between bytes, logical blocks, fragments, and disk sectors using fields from `uspi`.

## Dependencies
The header depends on Linux integer, kernel, stat, fs, workqueue, and division definitions. Byte-order conversion is intentionally not implemented here; fields use bitwise filesystem integer typedefs and are interpreted through `swab.h` helpers elsewhere.

## Integration Points
`super.c` uses the split superblock structures to parse mount metadata. `util.h` and allocation code use `ufs_buffer_head`, cylinder-group layouts, and bitmap offsets. Directory and name lookup code use `struct ufs_dir_entry` and name-size constants. Inode code uses UFS1/UFS2 inode layouts and direct/indirect block definitions.

## Risks
The header encodes disk ABI. Any structure packing, field offset, or macro error can make the filesystem read or write the wrong bytes. Many macros assume a local variable named `uspi`, and some also reference `sb`, so call-site context matters. UFS1/UFS2 differences, HP/Sun/BSD variants, and old cylinder-group formats increase the chance of flavor-specific mistakes.

## Test/Build Signals
Build signals include compile-time structure references across all UFS files and bitwise typed integer handling. Runtime signals include mounting UFS1 and UFS2 images, directory traversal, inode reads, block allocation/freeing, statfs free-count reporting, and exercising flavor-specific superblock and cylinder-group layouts.
