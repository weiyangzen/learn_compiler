# Research: sources/linux/fs/xfs/scrub/quota.c

## Purpose
This file scrubs quota metadata for one quota type: user, group, or project. It validates the quota inode's data fork layout and checks each dquot's backing block, limits, usage counters, and timers.

## Important APIs/Data Structures
`xchk_quota_to_dqtype` maps scrub type to XFS dquot type. `xchk_setup_quota` validates that quotas and the requested type are active, installs the relevant quota inode, and locks it. `struct xchk_quota_info` tracks scrub context and last seen id. `xchk_quota`, `xchk_quota_data_fork`, `xchk_quota_item`, and `xchk_quota_item_bmap` perform the actual checks.

## Control Flow
Setup obtains the quota inode for the selected type and locks it. Scrub first invokes generic metadata inode fork checking, then walks quota data fork extents to reject unwritten/delalloc mappings or mappings beyond the maximum dquot id. It unlocks the quota inode and iterates dquots via `xchk_dquot_iter`, checking monotonic ids, backing bmap identity, limit relationships, physical usage bounds, hard-limit overages, and timer state.

## Dependencies
The file depends on XFS quota manager state, dquot iteration helpers from `quota.h`, bmap reads, metadata inode fork scrub, percpu inode counters, and scrub error reporting.

## Integration Points
`quota_repair.c` fixes the problems detected here. `quotacheck.c` separately verifies summary usage counts by recomputing from all inodes; quota scrub validates individual quota records and the quota file structure.

## Risks
Reflink filesystems can legitimately have quota block counts larger than physical dblocks due to shared blocks, so scrub reports warnings instead of corruption in that case. Dquot locking must follow the order quota inode ILOCK then dquot qlock. Bad bmap records or timer states can block safe iteration.

## Test/Build Signals
Signals include `-ENOENT` for inactive quotas, `-EINVAL` for wrong scrub type, corruption/warning flags on quota file offsets, and early stop via `-ECANCELED` after corruption is found.
