# Research: sources/linux/fs/xfs/xfs_itable.c

## Purpose
This file implements XFS bulk inode reporting. It converts inode btree walks into `bulkstat` records for allocated inodes and `inumbers` records for inode allocation chunks, with formatter callbacks used by native and compat ioctl code.

## Important APIs and Data Structures
Public APIs include `xfs_bulkstat_one`, `xfs_bulkstat`, `xfs_bulkstat_to_bstat`, `xfs_inumbers`, and `xfs_inumbers_to_inogrp`. Internal structures include `struct xfs_bstat_chunk` and `struct xfs_inumbers_chunk`, which pair formatter callbacks with `struct xfs_ibulk`. The key output structures are `struct xfs_bulkstat`, `struct xfs_bstat`, `struct xfs_inumbers`, and `struct xfs_inogrp`.

## Control Flow
`xfs_bulkstat_one_int` igets each candidate inode with untrusted lookup semantics, skips missing/private/internal inodes unless metadata-directory output is requested, fills ownership, times, flags, extents, health, fork offsets, birth time, CoW extent size, device fields, and block counts, then calls the formatter. `xfs_bulkstat` allocates a reusable output buffer, creates an empty transaction for recursive buffer-lock detection, and walks allocated inodes through `xfs_iwalk`. `xfs_inumbers` walks inode btree records through `xfs_inobt_walk`, formats allocation masks and counts, and advances the cursor by inode chunk. Legacy conversion helpers down-convert v5 outputs to older ABI structures.

## Dependencies
The file depends on inode walking, inode btree record formats, inode cache lookup, quota/idmap ownership conversion, inode health reporting, transactions, allocation group geometry, and user-supplied formatter callbacks from ioctl code.

## Integration Points
`xfs_ioctl.c` and `xfs_ioctl32.c` call `xfs_bulkstat`, `xfs_bulkstat_one`, and `xfs_inumbers` with native or compat formatters. `xfs_iwalk.c` provides inode and inobt traversal. The `struct xfs_ibulk` request object is declared in `xfs_itable.h` and carries cursor, count, idmap, flags, and output buffer state.

## Risks
Bulkstat must not leak private metadata inode details unless explicitly requested for metadata directories. It must advance cursors consistently across skipped, missing, successful, and full-buffer cases so userspace can resume without loops or skipped errors. Idmapped mounts are rejected for bulkstat to avoid ambiguous ownership reporting. The unlinked-list reload path can force shutdown on corruption.

## Test and Build Signals
Build signals include compilation with inode walking, health, idmap, and ioctl formatter dependencies. Runtime signals include legacy and v5 bulkstat/inumbers ioctl tests, cursor-resume behavior, full-buffer `-ECANCELED` normalization, metadata directory reporting, private inode filtering, large extent count reporting, and idmapped mount rejection.
