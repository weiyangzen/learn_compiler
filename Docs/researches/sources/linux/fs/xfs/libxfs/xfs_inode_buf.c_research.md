# Research: sources/linux/fs/xfs/libxfs/xfs_inode_buf.c

## Purpose
Handles inode buffer verification, inode buffer reads, conversion between on-disk `xfs_dinode` and in-core `xfs_inode`, dinode CRC calculation, and validation of inode core fields and extent-size hints.

## Important APIs and Data Structures
Exports `xfs_inode_buf_ops`, `xfs_inode_buf_ra_ops`, `xfs_imap_to_bp`, `xfs_inode_from_disk_ts`, `xfs_inode_from_disk`, `xfs_inode_to_disk`, `xfs_dinode_verify`, `xfs_dinode_verify_metadir`, `xfs_dinode_calc_crc`, `xfs_inode_validate_extsize`, and `xfs_inode_validate_cowextsize`. Key structures include `struct xfs_dinode`, `struct xfs_inode`, `struct xfs_buf`, `struct xfs_mount`, and `struct xfs_ifork`.

## Control Flow
Read and write verifiers iterate every dinode in an inode buffer and check magic, version, and unlinked pointers; readahead failures are marked quietly for reread. `xfs_inode_from_disk` verifies the dinode, copies core fields, decodes timestamps, formats data and attr forks, initializes COW forks for reflink inodes, and updates metadata inode stats. `xfs_inode_to_disk` performs the reverse conversion and selects v2 or v3 fields. The dinode verifier checks CRCs, inode number, UUID, mode, fork formats, extent counters, fork offsets, feature-gated flags, metadir invariants, and block-count consistency.

## Dependencies
This file depends on XFS buffer verifiers, endian helpers, inode fork formatting, metadata file flags, quota-independent project IDs, health marking, transaction buffer reads, CRC helpers, and filesystem feature predicates such as v3 inodes, bigtime, reflink, rtreflink, metadir, and large extent counts.

## Integration Points
`xfs_imap_to_bp` is the buffer-loading bridge from inode mapping to verified disk buffers. Fork conversion delegates to `xfs_iformat_data_fork` and `xfs_iformat_attr_fork`. Inode flush code relies on `xfs_inode_to_disk` plus `xfs_dinode_calc_crc`. Scrub, repair, mount, recovery, and normal inode lookup all depend on the verifier's corruption decisions.

## Risks
The verifier encodes on-disk compatibility policy; relaxing or tightening checks can make filesystems appear corrupt or allow bad metadata through. Bigtime, large extent counters, metadir, and reflink/realtime combinations are feature-gated and easy to mishandle. Readahead verification deliberately reports differently from normal reads, so changing that behavior can affect recovery and debug-kernel panics.

## Test and Build Signals
Build signals include successful compilation with inode, buffer, metadir, and fork helpers. Runtime validation should include mounting v2/v3 inode filesystems, loading unused inodes, detecting corrupted inode buffers, exercising bigtime timestamps and large extent counters, and verifying extent-size hint rejection for invalid mode, realtime, and AG-size cases.
