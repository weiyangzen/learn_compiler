# Research: sources/linux/fs/xfs/xfs_attr_item.c

## Purpose
`xfs_attr_item.c` implements logged extended attribute intent and done items (`ATTRI`/`ATTRD`) for deferred xattr operations, parent pointer updates, and log recovery replay.

## Important APIs/Data Structures
- `xfs_attri_cache` and `xfs_attrd_cache` allocate intent and done log items.
- `struct xfs_attri_log_nameval` is a refcounted buffer holding logged names, values, replacement names, and replacement values.
- `xfs_attri_log_item` records the operation, inode, filters, lengths, and shared name/value buffer.
- `xfs_attrd_log_item` records completion of a prior intent.
- `xfs_attr_defer_add` creates deferred attr work from `xfs_da_args` and an `enum xfs_attr_defer_op`.
- `xfs_attr_defer_type` wires attr work into the generic XFS deferred operation framework.
- `xlog_attri_item_ops` and `xlog_attrd_item_ops` integrate with log recovery.

## Control Flow
Normal operation allocates a deferred `xfs_attr_intent`, derives the ATTRI operation flags, initializes the attr state machine, and queues it. When the transaction logs an intent, a shared name/value buffer is allocated if needed, an ATTRI item is initialized, and the log format is populated from `xfs_da_args`. Completion creates an ATTRD tied to the ATTRI. `xfs_attr_finish_item` advances the xattr state machine with `xfs_attr_set_iter`, returning `-EAGAIN` until the operation reaches `XFS_DAS_DONE`. Abort and cancel paths drop the ATTRI reference and free deferred state.

Recovery validates the logged format, operation, namespace, feature availability, name lengths, values, parent-pointer records, and inode number. It reconstructs `xfs_da_args` and deferred work from the log iovecs, attaches inode and attr fork state, allocates a recovery transaction, finishes the intent through the defer framework, and commits captured work. Done item recovery releases matching ATTRIs from the AIL. Relogging copies the existing operation and shares the name/value buffer to move the log tail forward.

## Dependencies
This file depends on XFS logging, AIL, deferred operations, xattr state machines, attr format validation, transaction reservations, inode recovery lookup, parent pointer validation, errortags, and log recovery iovec parsing.

## Integration Points
It sits between high-level attr set/remove/parent-pointer code and the transaction log. The generic deferred-op engine calls its create, done, finish, cancel, abort, recover, and relog callbacks. Log recovery registers the ATTRI/ATTRD item ops to replay incomplete attr updates after a crash.

## Risks
Name/value buffer lifetime is shared across deferred state and log items, so refcount correctness is critical. Recovery validation must reject malformed iovecs before large allocations. Parent-pointer operations require stricter feature and value checks. This snapshot has apparent duplicated or malformed lines in `xfs_attri_item_release`, `xfs_attri_validate`, and `xfs_attr_defer_add`, which are build-risk signals.

## Test/Build Signals
Coverage should include logged attr set, replace, remove, parent pointer set/remove/replace, transaction rolling with `-EAGAIN`, cancellation, relogging, and crash recovery with incomplete ATTRI but missing/present ATTRD. Fuzzed log recovery should cover bad iovec counts, invalid namespaces, names, values, and unsupported feature bits. A compiler build is essential because visible duplicated tokens would fail syntax checks.
