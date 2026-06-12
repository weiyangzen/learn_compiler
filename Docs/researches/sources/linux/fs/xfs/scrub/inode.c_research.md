# Research: sources/linux/fs/xfs/scrub/inode.c

## Purpose
`inode.c` sets up and scrubs inode core metadata. It validates on-disk inode fields, compares inode state to allocation and fork metadata, and handles cases where untrusted iget fails because the inode or inobt is corrupt.

## Important APIs/Data Structures
Public entry points are `xchk_setup_inode` and `xchk_inode`. Important helpers validate extsize/cowextsize hints, flags, timestamps, mode/format/size/count fields, finobt allocation state, fork block counts, reflink flags, and unlinked-list consistency.

## Control Flow
Setup either installs the opened inode or validates a handle inode. If safe iget fails with corruption-like errors, it locks AGI, retries, queries `xfs_imap`, and, when repair is possible, saves the imap through `xrep_setup_inode`. Scrub converts the incore inode to a disk dinode image, checks all core fields, optionally checks reflink sharing, validates unlinked-list membership, and cross-references allocation/rmap/shared/COW/fork counters.

## Dependencies
This file depends on XFS inode cache, inode allocation, AG setup, bmap utilities, reflink, realtime bitmap flags, rmap, scrub transaction and repair setup helpers.

## Integration Points
`inode_repair.c` consumes the saved imap when setup could not instantiate an inode. The scrub framework uses inode health flags via the health layer. Other scrubbers depend on inode core correctness before checking forks, dirs, xattrs, or parent pointers.

## Risks
Setup must distinguish nonexistent/free inodes from corrupt allocated inodes without marking corruption too early. Cross-reference checks rely on optional btree cursors and can be skipped or fail independently. Reflink flag and unlinked-list mismatches can indicate deeper fork or link-count issues.

## Test/Build Signals
Tests should cover opened-inode and handle-inode setup, corrupt dinode verifier failures, invalid flags/formats/sizes/timestamps, finobt mismatches, reflink flag drift, unlinked-list inconsistencies, and repair setup handoff.
