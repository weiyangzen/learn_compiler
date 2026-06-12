# Research: sources/linux/fs/xfs/scrub/quota_repair.c

## Purpose
This file repairs quota metadata problems that can be corrected locally and schedules a full quotacheck when usage counters cannot be trusted.

## Important APIs/Data Structures
The main entry point is `xrep_quota`. `struct xrep_quota_info` tracks scrub context and whether a future quotacheck is required. Important helpers include `xrep_quota_data_fork`, `xrep_quota_block`, `xrep_quota_item_bmap`, `xrep_quota_item`, and `xrep_quota_problems`.

## Control Flow
Repair retakes the quota inode ILOCK, repairs generic metadata inode forks, converts unwritten extents, truncates mappings beyond maximum dquot id, cancels CoW reservations, and repairs quota blocks that fail verifiers by rereading without buffer ops and rewriting every dquot in the chunk. It then rolls and unlocks the quota inode, iterates dquots, fills holes backing dquots, clamps soft limits to hard limits, caps impossible counters, adjusts timers, logs dirty dquots, and forces quotacheck if counts were guessed.

## Dependencies
The file depends on bmap write/convert, quota buffer verifiers, dquot transaction logging, quota defaults, reflink cleanup, deferred ops, and the shared dquot iterator.

## Integration Points
It repairs conditions detected by `quota.c` and uses `xrep_force_quotacheck` so `quotacheck` or mount-time quotacheck can recompute usage later. It updates quota CHKD state indirectly through repair helpers when needed.

## Risks
Rewriting an entire quota block must preserve correct magic, version, type, id sequence, uuid, checksum, and bigtime encoding. Counter caps are approximate; the file explicitly schedules quotacheck when true values must be recomputed. Locking order around quota inode and dquot qlock remains critical.

## Test/Build Signals
Runtime signals include tracepoints for filled bmap holes, repaired disk dquots, and repaired dquot items. Successful repair ends with `xrep_trans_commit`; failures surface from bmap, buffer, verifier, quota, and defer operations.
