# Research: sources/linux/fs/xfs/xfs_attr_item.h

## Purpose
`xfs_attr_item.h` defines the in-core structures and public queueing API for logged XFS extended attribute intent/done items.

## Important APIs/Data Structures
- `struct xfs_attri_log_nameval` stores refcounted log iovecs for old/new names and old/new values.
- `struct xfs_attri_log_item` embeds an `xfs_log_item`, refcount, name/value buffer pointer, and on-disk ATTRI log format.
- `struct xfs_attrd_log_item` embeds the ATTRD log item and links back to the ATTRI it completes.
- `xfs_attri_cache` and `xfs_attrd_cache` are the slab caches for these items.
- `enum xfs_attr_defer_op` exposes set, remove, and replace defer operations.
- `xfs_attr_defer_add` queues a logged attr operation.

## Control Flow
The header itself only provides data shape and declarations. Runtime flow is provided by `xfs_attr_item.c`, where deferred attr operations create ATTRIs, finish work, create ATTRDs, and recover logged intents.

## Dependencies
It depends on log item format definitions, `struct kvec`, `refcount_t`, XFS mount declarations, and the attr deferred-operation state provided elsewhere in XFS.

## Integration Points
High-level attr update code includes this header to queue operations without depending on the full log item implementation. Log initialization code uses the exported caches.

## Risks
The name/value buffer layout is implicit: payload bytes follow the struct, and the iovecs point into that tail area. Any allocator or copier must preserve that invariant. Parent pointer replace uses both new-name and new-value fields, while ordinary operations may leave them empty.

## Test/Build Signals
Compile users of `xfs_attr_defer_add` and slab-cache initialization. Runtime tests should exercise all enum operations so each field in `xfs_attri_log_nameval` is populated and released.
