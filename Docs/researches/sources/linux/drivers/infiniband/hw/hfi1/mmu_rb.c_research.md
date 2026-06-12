# Research: sources/linux/drivers/infiniband/hw/hfi1/mmu_rb.c

## Purpose
`mmu_rb.c` implements an MMU-notifier-backed interval-tree cache for memory ranges tracked by HFI1. It lets clients register address ranges, search and evict them, and receive removal callbacks when the owning process invalidates memory mappings.

## Important APIs and Data Structures
- `hfi1_mmu_rb_register()` allocates a cacheline-aligned `mmu_rb_handler`, initializes its interval tree, lists, lock, work item, callback ops, and MMU notifier, then registers against `current->mm`.
- `hfi1_mmu_rb_unregister()` unregisters the MMU notifier, flushes deletion work, removes all nodes from the tree, drops references, and releases the handler.
- `hfi1_mmu_rb_insert()` adds a non-overlapping `mmu_rb_node` to the interval tree and LRU list for the registered mm.
- `hfi1_mmu_rb_get_first()` searches for the first overlapping range and refreshes LRU position.
- `hfi1_mmu_rb_release()` queues a node for asynchronous removal through the handler workqueue.
- `hfi1_mmu_rb_evict()` walks the LRU list and asks the client `evict()` callback which unreferenced nodes to remove.
- `mmu_notifier_range_start()` removes invalidated ranges from the interval tree and queues them for removal.

## Control Flow
- Registration binds a handler to the current process memory map and installs `invalidate_range_start`.
- Insert checks `current->mm`, searches for overlaps with optional client filtering, and inserts into both interval tree and LRU list under the handler spinlock.
- MMU invalidation walks overlapping interval-tree nodes, removes them from the tree and LRU list, and drops the handler reference with a callback that queues deletion work while still under the lock.
- Asynchronous deletion moves pending nodes out of `del_list` under lock, then calls the client `remove()` callback without the spinlock so the callback may sleep.
- Unregister prevents new notifications, flushes pending work, removes every remaining node, and calls `remove()` through immediate reference release.

## Dependencies
- Includes Linux list, RCU list, MMU notifier, interval-tree, and scheduler/mm headers.
- Includes `mmu_rb.h` for node/handler definitions and `trace.h` for MMU tracepoints.
- Uses the generic interval tree macro `INTERVAL_TREE_DEFINE()`.
- Client callbacks are supplied through `struct mmu_rb_ops`.

## Integration Points
- HFI1 memory-registration or pinning code can use this file to track process virtual address ranges that must be invalidated on mm changes.
- The handler's `ops_arg` passes client-owned context into filter, evict, and remove callbacks.
- Workqueue selection is supplied by the caller, allowing removal to run in an HFI1-appropriate context.

## Risks
- `filter()` and `evict()` must not sleep because they are called under spinlock; only `remove()` may sleep.
- Range math uses `addr + len - 1`; callers must not pass zero lengths or overflowing ranges.
- Removal lifetime relies on `kref` discipline by clients; incorrect reference ownership can leak nodes or call `remove()` while still in use.
- `hfi1_mmu_rb_insert()` and `hfi1_mmu_rb_evict()` silently reject work from a different `current->mm`, so callers must invoke them from the owning mm context.

## Test and Build Signals
- Build signals include MMU notifier API compatibility and interval-tree macro expansion.
- Runtime tests should register a handler, insert overlapping and non-overlapping ranges, verify filtered search, trigger `munmap()` or process teardown invalidations, and confirm asynchronous `remove()` calls.
- Eviction tests should cover referenced nodes, unreferenced nodes, and `stop` behavior from the client callback.
