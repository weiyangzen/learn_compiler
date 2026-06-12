# Research: sources/linux/fs/xfs/xfs_extent_busy.h

## Purpose
This header exposes the busy-extent tracking interface used by the XFS allocator and transaction/discard paths to prevent unsafe reuse of recently freed blocks.

## Important APIs and Data Structures
- `struct xfs_extent_busy` records the group, block number, length, flags, rb-tree node, and transaction/discard list node for one busy range.
- `struct xfs_busy_extents` groups busy extents through discard completion and records the owner object to free after processing.
- `XFS_EXTENT_BUSY_DISCARDED` and `XFS_EXTENT_BUSY_SKIP_DISCARD` describe discard state and policy.
- Function prototypes cover insertion, discard insertion, clearing, searching, reuse, trimming, flushing, waiting, empty checks, tree allocation, and sort comparison.
- `xfs_extent_busy_sort` wraps `list_sort`.
- `xfs_group_has_extent_busy` declares that AGs always track busy extents, while zoned realtime groups do not.

## Control Flow
The header has no executable flow beyond the inline sort wrapper and the tracking predicate macro. Callers generally insert busy extents during extent freeing, ask the allocator to trim or flush around busy extents during allocation, and clear lists after transaction commit or discard completion.

## Dependencies
The header depends on rb-tree/list primitives, XFS block types, workqueues, group/mount/transaction forward declarations, and the generic list sorting API.

## Integration Points
Allocator code uses these prototypes to coordinate with transaction commit and discard code. Realtime group and zoned-device code use `xfs_group_has_extent_busy` to choose whether busy tracking is required for a group type.

## Risks
The structure is part of internal synchronization, so callers must not manipulate list or rb-tree fields directly. The predicate macro is a policy boundary for zoned realtime storage; applying busy logic to the wrong group type could cause unnecessary waits, while skipping it incorrectly could allow stale block reuse.

## Test and Build Signals
Build tests should compile both regular and realtime/zoned configurations. Functional tests should exercise discard and non-discard clear paths, group sorting, and allocations that must wait for busy generation changes.
