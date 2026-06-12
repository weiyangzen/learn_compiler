# Research: sources/linux/fs/xfs/scrub/repair.c

## Purpose
This file provides shared online repair infrastructure for XFS scrub. It dispatches repair attempts, rolls transactions while holding metadata locks, computes reservation estimates, initializes AG and rtgroup cursors, finds btree roots during header repair, resets reservations, and provides metadata inode repair helpers.

## Important APIs/Data Structures
Core APIs include `xrep_attempt`, `xrep_roll_ag_trans`, `xrep_roll_trans`, `xrep_defer_finish`, `xrep_calc_ag_resblks`, `xrep_calc_rtgroup_resblks`, `xrep_fix_freelist`, `xrep_find_ag_btree_roots`, `xrep_ag_btcur_init`, `xrep_ag_init`, `xrep_rtgroup_init`, `xrep_require_rtext_inuse`, `xrep_will_attempt`, `xrep_metadata_inode_forks`, and `xrep_setup_xfbtree`. `struct xrep_findroot` and `struct xrep_find_ag_btree` support root discovery.

## Control Flow
`xrep_attempt` clears existing scrub cursors, invokes the scrub type's repair function, records stats, and maps repair outcomes to re-scrub, retry, or returned error semantics. Transaction helpers preserve AG header buffer locks across rolls and deferred work completion. Reservation helpers estimate worst-case btree rebuild sizes from AGF/AGI or rtgroup geometry. Root finding scans rmap records for AG metadata owners, reads candidate blocks, verifies buffer structure, and records highest plausible roots. Metadata inode repair uses subordinate scrub contexts for inode and fork repair, then clears invalid metadata-inode state.

## Dependencies
This file ties together allocation, inode, rmap, refcount, realtime, quota, health, xfile, attr repair, and transaction subsystems. Many helpers are gated by `CONFIG_XFS_ONLINE_REPAIR`, `CONFIG_XFS_RT`, and `CONFIG_XFS_QUOTA`.

## Integration Points
All repairers in this file group use these helpers for transaction discipline, cursor initialization, block reservation, and final reservation reset. Scrub operation tables call `xrep_attempt` to run per-type repair functions.

## Risks
Repair code intentionally holds locks and modifies metadata; failures in buffer holding, cursor reset, or reservation accounting can cause deadlock, verifier failure, or inconsistent counters. Root discovery depends on rmap data and can refuse repair if AGFL or candidate blocks are unreliable.

## Test/Build Signals
Build coverage is configuration-sensitive. Runtime signals include repair stats fields, `-EAGAIN` re-scrub requests, `-ECHRNG` drain retries, `-EDEADLOCK` try-harder retries, and alert logging from `xrep_failure`.
