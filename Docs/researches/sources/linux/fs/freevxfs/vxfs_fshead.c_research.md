# Research: sources/linux/fs/freevxfs/vxfs_fshead.c

## Purpose
This file reads VxFS fileset headers and uses them to locate the structural inode list and primary inode list needed for normal inode lookup.

## Important APIs/Data Structures
The external API is `vxfs_read_fshead()`. Internal helper `vxfs_getfsh()` reads one fileset header block through a fake fileset-header inode. It uses `struct vxfs_fsh`, `struct vxfs_sb_info`, and `struct vxfs_inode_info`.

## Control Flow
`vxfs_read_fshead()` first reads the fileset header inode from the initial inode-list extent discovered by the OLT. It verifies that inode has the internal fileset-header type. It then reads structural and primary fileset headers, extracts inode-list inode numbers, reads and verifies the structural inode list, then reads and verifies the primary inode list.

## Dependencies
Dependencies include `vxfs_blkiget()` for buffer-cache metadata inode reads, `vxfs_stiget()` for structural inode lookup, `vxfs_bread()` for fileset header data, endian conversion helpers, and VxFS inode type macros.

## Integration Points
`vxfs_super.c` calls this during mount after `vxfs_read_olt()` and before root inode lookup. Later `vxfs_iget()` depends on `vsi_ilist`, while structural lookups depend on `vsi_stilist`.

## Risks
Failures during the multi-step mount setup require careful cleanup of partially acquired metadata inodes and temporary header copies. Wrong internal inode types or missing fileset headers abort the mount with `-EINVAL`.

## Test/Build Signals
Runtime signals include successful mount past fileset-header discovery, kernel errors such as "unable to read fsh inode" or "inode list inode is of wrong type", and successful root inode lookup immediately afterward.
