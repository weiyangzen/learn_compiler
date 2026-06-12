# Research: sources/linux/fs/xfs/scrub/quotacheck_repair.c

## Purpose
This file repairs quota usage counters by committing the live shadow counters computed by `quotacheck.c` into the actual dquots.

## Important APIs/Data Structures
The main entry point is `xrep_quotacheck`. `xqcheck_commit_dquot` adjusts a single dquot to match an `xqcheck_dquot`. `xqcheck_commit_dqtype` repairs all known dquots for a quota type and then creates/repairs observed dquots that normal iteration missed. `xqcheck_chkd_flags` computes the quota CHKD bits for active quota types.

## Control Flow
Repair first clears quota CHKD flags and commits that change, so a crash will force mount-time quotacheck. It then repairs user, group, and project dquots if their shadow arrays exist. For each dquot, it starts a transaction, locks the dquot, joins it, verifies the live iscan has not aborted, loads the observed counters, adjusts count and reserved fields by deltas, marks the observation repaired, logs dirty dquots, and commits. After all counters are committed, it starts a new transaction, restores CHKD flags, and commits.

## Dependencies
The file depends on live quotacheck data, dquot iteration, `xfs_qm_dqget`, dquot locking/logging, quota timer adjustment, sparse arrays, and scrub transaction helpers.

## Integration Points
It consumes `struct xqcheck` left in `sc->buf` by `quotacheck.c`. It uses the same shared dquot iterator as quota scrub/repair and creates missing dquots with allocation enabled when shadow observations prove they are needed.

## Risks
Repair must abort if the original live scan was aborted. Clearing CHKD before committing counters is intentional crash safety but means partial repair relies on later quotacheck. Reserved counters are adjusted by deltas and assume the shadow values are complete.

## Test/Build Signals
Runtime signals include CHKD flag transitions, tracepoints `trace_xrep_quotacheck_dquot`, transaction commit failures, and successful final restoration of CHKD bits.
