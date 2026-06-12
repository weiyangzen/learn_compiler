# Research: sources/linux/fs/xfs/scrub/nlinks_repair.c

## Purpose
This file repairs inode link counts using the live shadow counters collected by `nlinks.c`. It also repairs unlinked-list membership and can reconnect still-linked but parentless files by moving them into the orphanage.

## Important APIs/Data Structures
The setup entry point is `xrep_setup_nlinks`, which prepares the orphanage. The main repair entry point is `xrep_nlinks`. `xrep_nlinks_repair_inode` loads a `struct xchk_nlink` from `xnc->nlinks`, computes the desired total with `xchk_nlink_total`, and updates VFS/XFS inode state. `xrep_nlinks_iunlink_remove` removes inodes from the unlinked list when repaired link counts show they are reachable.

## Control Flow
Repair requires ftype support because it needs accurate child directory counts. `xrep_nlinks` starts a comparison iscan and visits allocated inodes. For each inode, it cancels the scrub transaction, prepares either an orphanage adoption transaction or a simpler link transaction, locks the inode, rereads the shadow counter under the nlinks mutex, and decides whether to adopt, remove from the unlinked list, add to the unlinked list, or change `i_nlink`.

## Dependencies
The file depends on the nlinks scrub dataset, orphanage/adoption helpers, inode scanning, XFS unlinked-list helpers, transactions, quota-aware directory/link reservations, and tempfile detection.

## Integration Points
It integrates tightly with `nlinks.c`: repair assumes the scrub-to-repair cycle has left live hooks and counter arrays active. It calls `xrep_adoption_move`, which emits directory update hooks so the live nlinks data remains coherent after reparenting into `/lost+found`.

## Risks
Repair must not run from incomplete observations, hence it checks `xchk_iscan_aborted`. Non-directory records with child counts are treated as unfixable. Orphanage adoption can be skipped if resources or locking fail, so the code falls back to simple link-count repair when possible. Lock ordering around inode and orphanage IOLOCK/ILOCK is the most important correctness risk.

## Test/Build Signals
The file is part of online repair and returns `-EOPNOTSUPP` for ftype-less filesystems. Verification signals include tracepoints `trace_xrep_nlinks_*`, transaction commit/roll errors, and successful mutation of `i_nlink` plus unlinked-list state.
