# Research: sources/linux/fs/xfs/xfs_dquot.h

## Purpose
Defines the in-core XFS dquot model and public quota object API.

## Important APIs/Data Structures
`struct xfs_dquot_res` tracks reserved/count, hard/soft limits, and timer for blocks, inodes, or realtime blocks. `struct xfs_dquot_pre` stores speculative preallocation watermarks. `struct xfs_dquot` contains LRU linkage, mount/type/id, `lockref`, disk location, resource counters, embedded `xfs_dq_logitem`, preallocation thresholds, mutex, flush completion, pin count, and pin waitqueue. Inline helpers cover limit checks, flush locking, type selection, quota-on checks, inode dquot lookup, enforcement checks, low-space checks, and reference holds.

## Control Flow
This header provides small inline decisions but no full workflow. Dquot users lock, reserve/account resources, mark dirty, log through the embedded log item, flush through `xfs_qm_dqflush`, and release references through `xfs_qm_dqrele`.

## Dependencies
Forward-declares mount and transaction structures and relies on XFS quota, inode, log item, and disk dquot types from including files.

## Integration Points
Included throughout quota accounting, transaction, inode, log item, recovery, and ioctl paths. The embedded log item connects dquot state to XFS journaling.

## Risks
The resource counters distinguish current usage from reserved usage; using the wrong field can break enforcement. Flush completion is a synchronization primitive, not a normal mutex. Root dquots and quota type flags have special rules, especially with bigtime and v4 group/project behavior.

## Test/Build Signals
Compilation catches missing declarations across quota-enabled code. Runtime signals include correct quota enforcement, low-space preallocation throttling, dquot flush wait behavior, and log recovery of dirty quota records.
