# Research: sources/linux/fs/xfs/scrub/quotacheck.c

## Purpose
This file implements live quotacheck: it recomputes quota usage counters from every inode while tracking concurrent quota updates, then compares shadow counts against live dquots.

## Important APIs/Data Structures
The setup and scrub entry points are `xchk_setup_quotacheck` and `xchk_quotacheck`. `struct xqcheck` from `quotacheck.h` holds per-type counter arrays, a mutex, an inode scan, quota transaction hooks, and a hash table of shadow transaction accounting. Local `struct xqcheck_dqtrx` records per-dquot transaction deltas, and `struct xqcheck_dqacct` groups those deltas by transaction id.

## Control Flow
Setup enables quota filesystem gates and allocates `struct xqcheck`. Scan setup creates sparse counter arrays for active quota types, initializes the transaction hash, starts an iscan, and installs quota transaction hooks. Collection scans all inodes, skips metadata/quota files, locks each data inode, counts data and realtime blocks, and adds one inode plus block usage to the relevant user/group/project shadow counters. Hooks record quota deltas for already scanned inodes and apply them to shadow counters when the real transaction commits. Comparison iterates each active dquot type, checks CHKD flags, compares dquot counters, and then checks observed dquots that were not encountered by normal dquot iteration.

## Dependencies
The file depends on inode scans, block counting, quota manager APIs, dquot iteration, sparse arrays, rhashtable, quota transaction notifier hooks, and scrub transaction management.

## Integration Points
`quotacheck_repair.c` consumes the live shadow counter arrays left by this file. The hook ordering is important: apply hooks clean up shadow transaction objects, while mod hooks create/update them.

## Risks
Incomplete scans are dangerous because repair shares the data; every collection or hook failure aborts the iscan and sets incomplete. Transaction-shadow refcount handling must not leak or free active state. Realtime files require reading data fork extents to distinguish realtime block usage.

## Test/Build Signals
Runtime signals include quota CHKD corruption, `xchk_qcheck_set_corrupt`, incomplete flags after aborted scans, and tracepoints around quota counter repair users. Successful setup requires active quotas and hook installation.
