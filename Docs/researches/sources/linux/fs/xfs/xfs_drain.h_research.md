# Research: sources/linux/fs/xfs/xfs_drain.h

## Purpose
Declares the optional XFS deferred-intent drain mechanism and documents the concurrency contract for allocation/realtime group metadata checks.

## Important APIs/Data Structures
When `CONFIG_XFS_DRAIN_INTENTS` is enabled, `struct xfs_defer_drain` contains an atomic pending count and waitqueue. The header declares drain init/free, waiter static-key enable/disable, group intent get/put, drain, and busy checks. Without the config, `struct xfs_defer_drain` is empty and group intent get/put map directly to normal group refcount helpers.

## Control Flow
The enabled contract is: deferred work declares intent by acquiring a group and incrementing the counter, keeps it for the whole deferred item lifetime, and releases it after finish/cancel. Waiters block until the counter reaches zero. The disabled config removes all waiting behavior.

## Dependencies
Forward-declares XFS group and perag structures; enabled implementation depends on XFS mount, fsblock, and group-type definitions from consumers.

## Integration Points
Used by deferred operation code and online fsck/scrub/repair paths that need stable group metadata across transaction rolls.

## Risks
The comments are part of the correctness contract: counters must cover parent and child deferred items across rolls. Code compiled without drain intents will not provide scrub synchronization beyond normal group references.

## Test/Build Signals
Builds should succeed with and without `CONFIG_XFS_DRAIN_INTENTS`. Runtime signals include scrub waiting only when intent drain support is active and no leaks in `dr_count` at free time.
