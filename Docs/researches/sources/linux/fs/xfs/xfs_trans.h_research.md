# Research: sources/linux/fs/xfs/xfs_trans.h

## Purpose
`xfs_trans.h` declares the kernel-only XFS transaction subsystem interface. It defines the common log item structure and operation table, the active transaction structure, transaction item flags, small inline helpers, and the public transaction, buffer, inode, quota-aware allocation, commit, cancel, roll, and AIL entry points used by XFS metadata code.

## Important APIs/Data Structures
- `struct xfs_log_item` is the common embedded object for items that can be joined to transactions and tracked by the AIL/CIL. It stores AIL and transaction list links, last on-disk LSN, log/AIL pointers, item type, flags, optional buffer pointer, CIL list/vector state, sequence number, and commit ordering id.
- `XFS_LI_IN_AIL`, `XFS_LI_ABORTED`, `XFS_LI_FAILED`, `XFS_LI_DIRTY`, `XFS_LI_WHITEOUT`, and `XFS_LI_FLUSHING` define atomic log-item state bits; `XFS_LI_FLAGS` provides printable names for tracing.
- `struct xfs_item_ops` is the polymorphic interface for log items. It provides size, format, pin, unpin, sort, precommit, committing, committed, push, release, match, and intent lookup callbacks.
- `XFS_ITEM_RELEASE_WHEN_COMMITTED`, `XFS_ITEM_INTENT`, and `XFS_ITEM_INTENT_DONE` classify log item behavior. `xlog_item_is_intent` and `xlog_item_is_intent_done` test those classes.
- `typedef struct xfs_trans` records reservation and mutation state for an active transaction: log reservation/count, reserved and used data blocks, reserved and used realtime extents, flags, highest locked AG, log ticket, mount pointer, dquot accounting pointer, superblock deltas, transaction log item list, busy extent list, deferred operation list, and saved process allocation flags.
- Public APIs include allocation (`xfs_trans_alloc`, `xfs_trans_alloc_empty`), extra reservation (`xfs_trans_reserve_more`), superblock mutation (`xfs_trans_mod_sb`), buffer acquisition/logging helpers, inode join/logging helpers, commit/roll/cancel, AIL init/destroy, and higher-level quota-aware transaction allocators.
- `xfs_trans_set_context` and `xfs_trans_clear_context` save and restore `memalloc_nofs` state for transaction execution.

## Control Flow
The header models the transaction system as a transaction object that owns lists of log items, busy extents, and deferred operations while accumulating resource reservations and superblock deltas. Callers allocate a transaction, join buffers or inodes through the declared helpers, mark dirty ranges or inode fields, adjust counters with `xfs_trans_mod_sb`, and end through commit, roll, or cancel.

Log items plug into the transaction machinery through `struct xfs_item_ops`. During commit, transaction code can sort items with `iop_sort`, ask dirty items to finish `iop_precommit`, format them into log vectors with `iop_format`, pin/unpin them around log I/O, and release or push them through callbacks. Intent and intent-done flags let deferred operation and recovery code distinguish pending work from completed work markers.

Buffer helper declarations separate map-based APIs from single-range inline wrappers. `xfs_trans_get_buf` and `xfs_trans_read_buf` create a single `xfs_buf_map` with `DEFINE_SINGLE_BUF_MAP` and forward to the map-based functions, keeping common single-buffer callers concise.

The NOFS context helpers define transaction allocation context boundaries. Allocation enters `memalloc_nofs_save` when a transaction is created or resumed after rolling and restores it when the transaction is freed, reducing filesystem recursion risk during memory reclaim.

## Dependencies
- Forward-declares transaction, log, buffer, inode, dquot, btree, mount, and intent item structures to keep this interface lightweight.
- Depends on common kernel list types and XFS scalar types supplied by headers included before or with this file, such as `struct list_head`, `xfs_lsn_t`, `xfs_csn_t`, `xfs_agnumber_t`, `xfs_daddr_t`, and `xfs_buf_flags_t`.
- Depends on transaction flag definitions, superblock delta field identifiers, buffer log format types, and helper macros defined in neighboring XFS headers.
- Depends on memory allocation context helpers `memalloc_nofs_save` and `memalloc_nofs_restore`.

## Integration Points
- `xfs_trans.c` implements many lifecycle APIs declared here, including transaction allocation, reservation growth, superblock delta recording, commit, roll, cancel, and high-level inode/directory allocation helpers.
- Buffer transaction operations are implemented by buffer/log item code and are exposed here so metadata callers can read, join, dirty, hold, invalidate, and log buffers under a transaction.
- Inode transaction operations expose join and logging APIs used by file metadata changes and higher-level inode helper flows.
- AIL init/destroy declarations connect mount setup/teardown with the log item tracking subsystem.
- The log item operation table integrates individual metadata object implementations with shared transaction, CIL, AIL, and recovery handling.

## Risks
- `struct xfs_trans` is a central shared contract. Adding or changing fields affects allocation, commit, cancel, roll, quota, deferred operations, and superblock accounting code.
- Log item flags are updated with atomic bit operations because state can race; callers must not treat them as ordinary protected fields unless they hold the correct subsystem locks.
- `struct xfs_item_ops` callbacks are optional in places, but transaction code assumes required callbacks are present for each item type's lifecycle. Missing or mismatched callbacks can cause lost logging, stuck AIL items, or unreleased resources.
- NOFS context handling must remain balanced across allocation, free, and transaction rolling to avoid reclaim recursion or leaking process allocation state.
- Inline buffer wrappers rely on valid single-map construction; callers needing discontiguous buffers must use the map-based APIs directly.

## Test/Build Signals
- Build signals include successful compilation of all users of transaction, buffer, inode, dquot, and log item APIs declared here.
- Trace output that prints `XFS_LI_FLAGS` should continue to render log item state names correctly after flag changes.
- Transaction lifecycle tests should validate that joined buffers/inodes are released on commit and cancel, dirty log items are formatted and pinned, and AIL push results map to `XFS_ITEM_SUCCESS`, `XFS_ITEM_PINNED`, `XFS_ITEM_LOCKED`, or `XFS_ITEM_FLUSHING`.
- Lockdep and memory reclaim testing are useful signals for balanced `memalloc_nofs` context handling.
- Quota, realtime, deferred operation, recovery, and transaction roll tests exercise the declarations that combine `struct xfs_trans`, log item operations, and higher-level helper APIs.
