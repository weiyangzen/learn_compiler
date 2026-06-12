# Research: sources/linux/fs/omfs/omfs.h

## Purpose
This header defines OMFS in-memory filesystem state, common helpers, and cross-file function declarations. It is the internal interface shared by bitmap, directory, file, and inode implementation files.

## Important APIs and Data Structures
- `struct omfs_sb_info` stores mount-wide state: block counts, bitmap/root inode locations, block sizes, mirror count, cluster size, block-shift conversion, in-memory bitmap array, bitmap mutex, uid/gid, and directory/file masks.
- `clus_to_blk()` converts an OMFS cluster/filesystem block number into the Linux block number using `s_block_shift`.
- `OMFS_SB()` retrieves `struct omfs_sb_info` from `super_block->s_fs_info`.
- Function declarations are grouped by implementation file: bitmap allocation/free APIs, directory operation tables and helpers, file operation/address-space tables and extent helpers, and inode/super helpers.

## Control Flow
- Implementation files include this header to share the same in-memory state and operation tables.
- Mount code initializes `struct omfs_sb_info`; all later directory, file, bitmap, and inode paths access it through `OMFS_SB()`.
- Logical OMFS block addresses are converted with `clus_to_blk()` before buffer-head reads.

## Dependencies
- Includes Linux module and filesystem core headers.
- Includes `omfs_fs.h` for on-disk constants and structure definitions used by declarations.
- Assumes buffer-head, inode, superblock, and address-space types are visible through included kernel headers.

## Integration Points
- `bitmap.c` owns allocation APIs declared here.
- `dir.c` owns directory operation tables and `omfs_make_empty()`/`omfs_is_bad()`.
- `file.c` owns regular file operations, address-space operations, and truncate/extent initialization helpers.
- `inode.c` owns block read, inode load/allocation, and sync helpers.

## Risks
- The header declares `omfs_reserve_block()` and `omfs_find_empty_block()`, but those functions are not implemented in the listed OMFS source files. If no other source supplies them, these are stale declarations.
- `clus_to_blk()` assumes `s_block_shift` is correctly derived from block sizes and that the shift conversion cannot overflow the sector type.
- Shared mutable state such as `s_imap` must be accessed under `s_bitmap_lock` by callers that mutate it.

## Test and Build Signals
- Full OMFS builds should catch stale declarations only if referenced; unused stale prototypes may remain silent.
- Compile coverage across all four OMFS implementation files validates operation table declarations and shared helper prototypes.
- Runtime block mapping depends on correct `s_block_shift`; mount tests with different valid block/sysblock ratios should verify reads resolve to the expected sectors.
