# Research: sources/linux/fs/ext2/ext2.h

## Purpose
This header is the central ext2 private interface. It defines ext2 on-disk structures, in-memory superblock and inode state, mount/feature/flag constants, bitmap helpers, group geometry helpers, and cross-file function prototypes.

## Important APIs/Data Structures
- `struct ext2_sb_info` stores in-memory superblock data: geometry, group descriptors, mount options, counters, locks, reservation tree, xattr cache, and DAX state.
- `struct ext2_inode_info` extends VFS inode state with ext2 block pointers, flags, ACL/xattr fields, block group, reservation data, directory lookup cache, truncate/meta locks, orphan/quota fields, and metadata buffer tracking.
- `struct ext2_super_block`, `struct ext2_inode`, `struct ext2_group_desc`, and directory entry structs define the little-endian disk format.
- Mount, feature, inode-flag, allocation, ioctl, and filesystem-state constants provide the shared vocabulary used across ext2 source files.
- Inline helpers include `EXT2_SB()`, `EXT2_I()`, `ext2_mask_flags()`, group first/last block computations, feature-bit macros, and little-endian bitmap operations.

## Control Flow
The header has no standalone runtime control flow, but it shapes control flow across ext2 by declaring the operations implemented in `balloc.c`, `dir.c`, `ialloc.c`, `inode.c`, `ioctl.c`, `namei.c`, and super/symlink/xattr files. Inline helpers are used directly on hot paths for flag masking, group geometry, and bitmap access.

## Dependencies
It depends on generic Linux filesystem, ext2 public format, blockgroup lock, percpu counter, rbtree, MM, and highmem headers. Optional fields depend on `CONFIG_EXT2_FS_XATTR` and `CONFIG_QUOTA`. DAX, xattr cache, and metadata-buffer structures are referenced through kernel types.

## Integration Points
- Every ext2 C file in this subset includes this header.
- The VFS operation tables declared here are filled in `dir.c`, `file.c`, `inode.c`, `namei.c`, and symlink code outside this subset.
- Feature and mount-option macros connect mount parsing in `super.c` to behavior in allocation, inode, directory, ACL, xattr, and DAX paths.
- On-disk structure definitions must remain compatible with ext2 images and user-space tooling.

## Risks
- Any change to disk structures or constants can break filesystem compatibility.
- `EXT2_FEATURE_*_SUPP` masks govern mount compatibility; mistakes can mount unsupported filesystems or reject valid ones.
- Inline geometry and bitmap helpers are used by allocation/free paths; arithmetic overflow or off-by-one bugs can corrupt metadata.
- Conditional stubs/prototypes must remain consistent with optional object inclusion to avoid build or runtime hook mismatches.

## Test/Build Signals
- Compile coverage with combinations of xattr, ACL, security, quota, and DAX options is important because this header controls conditional fields and prototypes.
- Filesystem image tests should verify that feature masks, inode flags, block group geometry, and directory entry lengths match ext2 disk format expectations.
- Sparse/endianness-aware builds should check little-endian field use in disk structures and bitmap operations.
