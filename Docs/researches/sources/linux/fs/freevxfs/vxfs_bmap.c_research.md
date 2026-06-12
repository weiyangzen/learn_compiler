# Research: sources/linux/fs/freevxfs/vxfs_bmap.c

## Purpose
This file maps VxFS logical inode blocks to physical disk blocks. It supports ext4-style extent organization and typed extent organization used by VxFS inodes.

## Important APIs/Data Structures
The exported internal API is `vxfs_bmap1()`. Internal helpers are `vxfs_bmap_ext4()`, `vxfs_bmap_typed()`, and `vxfs_bmap_indir()`. It uses `struct vxfs_inode_info`, `struct vxfs_ext4`, `struct direct`, `struct vxfs_typed`, and `struct vxfs_typed_dev4`.

## Control Flow
`vxfs_bmap1()` dispatches by inode organization: `VXFS_ISEXT4()` uses direct and indirect extent arrays, `VXFS_ISTYPED()` walks typed records, and unsupported `NONE` or `IMMED` organizations return zero after warning. Typed mapping scans in-inode typed entries, follows indirect typed entries recursively, and returns a physical block for data entries covering the logical block.

## Dependencies
Dependencies include buffer-head reads with `sb_bread()`, superblock block size, byte-order helpers from `vxfs.h`, and inode layout definitions from `vxfs_inode.h`.

## Integration Points
`vxfs_subr.c` calls `vxfs_bmap1()` from `vxfs_getblk()` and `vxfs_bread()`. Fileset header and inode-list reads depend on this mapping before normal VFS reads are fully available.

## Risks
Risks include unsupported DEV4 typed extents, recursion depth for indirect extents, malformed extent sizes, zero block returns becoming read errors, and a fragile indirect-index calculation in the ext4-style path. The driver is read-only, so failures generally prevent reads rather than corrupting media.

## Test/Build Signals
Build coverage requires the mapping helper referenced by `vxfs_subr.c`. Runtime signals include successful reads of regular files and metadata in both ext4 and typed organization formats, warnings for unsupported org types or DEV4 extents, and `-EIO` surfacing from callers when mapping returns zero.
