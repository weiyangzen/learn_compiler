# Research: sources/linux/fs/ocfs2/symlink.h

## Purpose
This header declares OCFS2 symlink operation tables and provides the inline predicate used to identify fast symlink inodes.

## Important APIs and Data Structures
`ocfs2_symlink_inode_operations` is the exported inode operation table for symlink inodes. `ocfs2_fast_symlink_aops` is the address-space operation table used to read inline symlink targets. `ocfs2_inode_is_fast_symlink()` returns true when the inode mode is symlink and `i_blocks == 0`, indicating no external data blocks are allocated for the target.

## Control Flow
Inode setup code checks `ocfs2_inode_is_fast_symlink()` and can attach fast symlink address-space operations when the target is inline. VFS symlink calls then use the declared operation tables implemented in `symlink.c`.

## Dependencies
The header depends on VFS `struct inode`, mode helpers such as `S_ISLNK()`, and operation table types from Linux fs headers. It relies on OCFS2's convention that fast symlinks consume zero allocated blocks.

## Integration Points
OCFS2 inode loading and symlink creation paths include this header to decide operation assignments. The predicate connects on-disk allocation state (`i_blocks`) with the VFS operation path used by `symlink.c`.

## Risks
The fast-symlink predicate is simple and assumes `i_blocks == 0` reliably distinguishes inline symlink data. If inode accounting is wrong or a future format stores inline symlink data while also accounting blocks differently, operation selection could read the target from the wrong location.

## Test and Build Signals
Build signals include all symlink operation table references resolving to `symlink.c`. Runtime tests should create fast and non-fast symlinks, confirm only zero-block symlinks use the fast read path, and verify inode block accounting remains consistent after symlink creation and deletion.
