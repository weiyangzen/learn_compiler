# Research: sources/linux/fs/xfs/libxfs/xfs_log_recover.h

## Purpose
Declares internal log recovery structures, item operation callbacks, recovery pass constants, cancelled-buffer helpers, recovered inode helpers, and intent recovery interfaces.

## Important APIs and Data Structures
Defines `enum xlog_recover_reorder`, `struct xlog_recover_item_ops`, `struct xlog_recover_item`, and `struct xlog_recover`. Declares per-log-item operation tables for inode, buffer, dquot, quotaoff, all deferred intent/done families, attr items, and realtime variants. Provides `ITEM_TYPE`, recovery pass constants, readahead/cancel helpers, inode lookup helpers, intent release and finish functions, and inline `xlog_recover_resv`.

## Control Flow
Recovery code groups regions into `xlog_recover_item` structures, assigns `ri_ops` based on the item type, optionally reorders items, then runs pass1 and pass2 callbacks. Intent recovery creates in-core intent items on pass2 and releases them when done items are replayed. `xlog_recover_resv` transforms a normal reservation into a one-step recovery reservation by forcing `tr_logcount` to one.

## Dependencies
Depends on log format item type codes, Linux lists and hlist nodes, `struct kvec`, transaction reservations, defer operation types, XFS log and inode types, and buffer cancellation tables.

## Integration Points
Included by log recovery implementation files and individual log item recovery modules. The `xlog_recover_item_ops` contract is the integration surface for each log item family. Deferred operation recovery plugs into the generic defer framework through `xlog_recover_intent_item` and `xlog_recover_finish_intent`.

## Risks
Incorrect reorder decisions can replay dependent items in the wrong order. Intent items pin the AIL during recovery, so reservation sizing must avoid grant-space livelock. `ITEM_TYPE` assumes the first recovered region begins with the type field, matching log format contracts.

## Test and Build Signals
Build signals are unresolved operation tables or mismatched callback signatures. Runtime coverage includes recovery of dirty logs with buffers, inode buffers, cancelled buffers, quota items, attr operations, and all deferred intent/done item types.
