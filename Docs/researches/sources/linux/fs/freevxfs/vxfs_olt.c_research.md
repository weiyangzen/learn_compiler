# Research: sources/linux/fs/freevxfs/vxfs_olt.c

## Purpose
This file reads and parses the VxFS Object Location Table, which locates mount-critical metadata such as the fileset header inode and initial inode-list extent.

## Important APIs/Data Structures
The external API is `vxfs_read_olt()`. Internal helpers include `vxfs_get_fshead()`, `vxfs_get_ilist()`, and `vxfs_oblock()`. It uses `struct vxfs_olt`, `struct vxfs_oltcommon`, `struct vxfs_oltfshead`, and `struct vxfs_oltilist`.

## Control Flow
`vxfs_read_olt()` reads the OLT block derived from the superblock's OLT extent and original block size, validates `VXFS_OLT_MAGIC`, rejects multi-block OLT extents, then walks records from the OLT header end to the extent end. It records `vsi_fshino` for fileset header entries and `vsi_iext` for initial inode-list entries, returning success only if both were found.

## Dependencies
Dependencies include buffer-head reads, superblock block-size state, byte-order helpers, OLT structures, and superblock-private state in `struct vxfs_sb_info`.

## Integration Points
`vxfs_super.c` calls `vxfs_read_olt()` during mount after the raw superblock is validated and final block size is set. `vxfs_fshead.c` consumes the metadata locations populated here.

## Risks
The implementation supports only OLT size one and ignores all OLT record types except filesystem header and initial inode list. Malformed record sizes can disturb the record walk. Missing required records abort mount with `-EINVAL`.

## Test/Build Signals
Runtime signals include successful mount-time OLT validation, notice logs for invalid OLT magic or `oltsize > 1`, and populated `vsi_fshino` plus `vsi_iext` before fileset-header parsing.
