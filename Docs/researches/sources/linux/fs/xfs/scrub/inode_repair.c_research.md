# Research: sources/linux/fs/xfs/scrub/inode_repair.c

## Purpose
`inode_repair.c` repairs inode core records. It handles raw ondisk dinodes that cannot pass verifiers, then repairs incore inode fields that scrub found corrupt or cross-corrupt.

## Important APIs/Data Structures
`struct xrep_inode` stores the saved imap, block and extent counts discovered from rmaps, sick masks to set after zapping forks, ACL-zap state, and an inode scanner for recovering file type from directory entries. Public entry points are `xrep_setup_inode` and `xrep_inode`.

## Control Flow
If iget failed, repair counts all data and realtime rmaps for the inode, reads the inode cluster buffer, fixes buffer-verifier fields, reconstructs immutable dinode header fields, repairs mode, flags, size, extent hints, and bad forks, logs the buffer, retries iget, commits, attaches quota state, and marks zapped structures sick. For incore inodes, repair recalculates block and extent counters from forks, creates attr forks needed for parent pointers, clamps timestamps, sanitizes flags and ids, fixes directory sizes and extent hints, clears reflink if possible, and repairs unlinked-list membership.

## Dependencies
This file depends on inode buffer and fork verifiers, bmap and rmap APIs, realtime rmap/refcount metadata, directory scanning, live inode scan, quota repair triggers, attr fork creation, reflink cleanup, and transaction rolling.

## Integration Points
`inode.c` calls `xrep_setup_inode` when it has an imap but no incore inode. Later bmap, directory, symlink, attr, parent pointer, and quota repairs are expected to handle data lost or marked zapped here.

## Risks
Some repairs make conservative security decisions: bad modes become root-owned restricted files, ACL-bearing attr forks may be zapped, and setuid/setgid bits are cleared after id repair. Rmap is required for raw dinode recovery. Zapping forks may leak or defer recovery of mappings to later repair stages.

## Test/Build Signals
Tests should cover verifier-failing dinodes, mode recovery via ftype scans, fork zapping, quota-check scheduling, id/timestamp/flag cleanup, directory size recomputation, reflink flag clearing, and unlinked-list repair.
