# Research: sources/linux/fs/xfs/xfs_fsops.c

## Purpose
This file implements filesystem-level operations for growfs, log grow stubs, reserved block management, user-initiated shutdown, forced shutdown reporting, and per-AG/metafile reserve setup and teardown.

## Important APIs and Data Structures
- `xfs_growfs_data`, `xfs_growfs_log`, `xfs_reserve_blocks`, and `xfs_fs_goingdown` are ioctl-facing filesystem operation helpers.
- `xfs_do_force_shutdown` performs the actual one-time shutdown transition and reporting.
- `xfs_fs_reserve_ag_blocks` and `xfs_fs_unreserve_ag_blocks` manage per-AG and realtime metadata reserve pools.
- `xfs_resizefs_init_new_ags`, `xfs_growfs_data_private`, `xfs_growfs_log_private`, and `xfs_growfs_imaxpct` are internal growfs helpers.

## Control Flow
Data growfs requires `CAP_SYS_ADMIN` and `m_growlock`, rejects changing data size when an internal realtime section exists, updates `imaxpct` in a separate transaction, then grows or rejects unsupported shrink cases. The private grow path validates new block count, probes the target end block, checks realtime geometry, computes AG deltas, initializes new perag structures, creates new AG headers or shrinks the last AG, logs superblock counter changes transactionally, commits synchronously, updates mount geometry, reserves AG metadata blocks, and recomputes realtime btree maxlevels.

`xfs_reserve_blocks` adjusts a free-counter reserve under `m_sb_lock`, returning unused blocks or attempting a partial reservation from available free space. `xfs_fs_goingdown` maps user flags to freeze/thaw or shutdown modes. `xfs_do_force_shutdown` atomically marks shutdown, shuts down the log, reports tagged alerts, notifies fserror and healthmon, and avoids duplicate shutdown processing.

## Dependencies
The file depends on superblock validation, AG initialization/shrink/extend, transactions, log forcing/shutdown, free counters, AG reservations, realtime allocation and btree geometry, metafile reserves, mount locking, Linux freezer and fserror reporting, health monitoring, and tracepoints.

## Integration Points
Ioctl code calls the growfs, reserve, and goingdown entry points. Mount and growfs paths call AG reserve setup. Error paths throughout XFS invoke `xfs_do_force_shutdown` through shutdown macros.

## Risks
Growfs must keep on-disk superblock updates atomic relative to newly initialized AG headers. Shrink support is deliberately incomplete and rejected for most cases. Reserve accounting has TOCTOU behavior because per-cpu free counters can change outside `m_sb_lock`. Shutdown must be first-writer-wins to avoid log shutdown races and repeated alerts.

## Test and Build Signals
Tests should cover data growth adding AGs, extending the last AG, imaxpct-only changes, unsupported shrink rejection, reserve increase/decrease/partial fill, user goingdown modes, and reserve init ENOSPC tolerance. Build coverage should include realtime, metadir/metafile, and healthmon configurations.
