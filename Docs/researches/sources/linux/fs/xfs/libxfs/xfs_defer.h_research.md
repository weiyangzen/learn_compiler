# Research: sources/linux/fs/xfs/libxfs/xfs_defer.h

## Purpose
Defines the public interface and shared data structures for XFS deferred operations. The header describes pending work groups, operation-type callbacks, held resources, recovery capture state, lifecycle functions, cache setup, and pause/barrier controls.

## Important APIs/Data Structures
- `struct xfs_defer_pending` groups work items of one deferred operation type, with list linkage, work list, intent log item, done log item, callback table, count, and flags.
- `XFS_DEFER_PAUSED` marks a pending group that should keep its intent alive but not be finished during the current finish loop.
- `struct xfs_defer_op_type` is the polymorphic callback table for each deferred operation family: create intent, abort intent, create done, finish item, cleanup, cancel, recover, and relog.
- Extern operation types include bmap, refcount, realtime refcount, rmap, realtime rmap, extent free, AGFL free, realtime extent free, attr, and exchange maps.
- `struct xfs_defer_resources` records buffers and inodes that must remain held across a transaction roll.
- `struct xfs_defer_capture` records detached dfops, transaction flags, remaining reservations, log reservation, and held resources for recovery continuation.
- `xfs_defer_add_item` is the inline helper that appends a work item to a pending group and increments its count.

## Control Flow
Callers queue work with `xfs_defer_add` and then finish with `xfs_defer_finish` or `xfs_defer_finish_noroll`. The operation-type callbacks define how the generic engine logs intents, logs done items, finishes each item, cancels unfinished items, and replays recovered work. Recovery callers can capture deferred work, commit it, and later continue it with saved resources.

## Dependencies
- Forward-declares btree cursor and deferred capture types while relying on transaction, list, log item, inode, and buffer types from surrounding XFS headers.
- Exported callback tables are implemented by separate XFS subsystems such as bmap, refcount, rmap, allocator, attr, and exchange maps.
- Constants for held resource limits encode assumptions from rename and parent pointer operations.

## Integration Points
- Included by transaction users that need to schedule metadata work after the initial transaction step.
- Connects subsystem-specific intent items to the generic deferred operation engine.
- Recovery functions bridge log intent replay with normal deferred operation completion.
- Pause and barrier APIs let higher-level code shape ordering when adjacent deferred items must not merge or must not finish yet.

## Risks
- Callback implementers must honor the contract for list ownership, item counts, retry semantics, and cleanup or the generic engine can leak work or replay incorrectly.
- The resource limits are small fixed arrays; callers adding more held resources must update limits and save/restore logic together.
- `XFS_DEFER_PAUSED` can create persistent pending work if never unpaused.
- `max_items` controls intent size; setting it too high risks transaction reservation overflow, while too low increases rolling overhead.

## Test/Build Signals
- Compile-time signal comes from all deferred operation implementations matching `struct xfs_defer_op_type`.
- Runtime validation comes from metadata-heavy operations that force transaction rolls and log recovery.
- Debug builds check pause state assumptions and permanent-log-reservation requirements.
