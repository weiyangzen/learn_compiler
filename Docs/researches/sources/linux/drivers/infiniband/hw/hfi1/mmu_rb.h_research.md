# Research: sources/linux/drivers/infiniband/hw/hfi1/mmu_rb.h

## Purpose
`mmu_rb.h` declares the HFI1 MMU range-cache API and its core node, callback, and handler structures. It is the public contract for clients that want MMU-notifier invalidation tied to an interval tree and LRU eviction policy.

## Important APIs and Data Structures
- `struct mmu_rb_node` stores an address range, interval-tree node, backpointer to its handler, list node, cached last address, and `kref`.
- `struct mmu_rb_ops` supplies optional overlap filtering, required removal, and eviction-selection callbacks.
- `struct mmu_rb_handler` owns the MMU notifier, spinlock, cached RB root, client ops context, LRU list, deletion work item, deletion list, workqueue, and raw allocation pointer.
- Public functions register/unregister a handler, insert nodes, release references, evict nodes, and search for the first overlapping node.

## Control Flow
- The header itself has no runtime flow; it defines how callers interact with `mmu_rb.c`.
- Clients allocate/initialize `mmu_rb_node` objects, register a handler, insert nodes, use `hfi1_mmu_rb_get_first()` under the handler lock for lookups, and release nodes through kref callbacks.
- Eviction and MMU invalidation eventually drive the `remove()` callback declared here.

## Dependencies
- Includes `hfi.h`, which supplies kernel and HFI1 context needed by users of this API.
- Uses Linux `mmu_notifier`, `spinlock_t`, `rb_root_cached`, `list_head`, `work_struct`, `workqueue_struct`, and `kref` types.

## Integration Points
- This header is included by memory-management implementation code and by HFI1 clients that track user virtual address ranges.
- The callback comments document the locking contract consumed by `mmu_rb.c`: `filter` and `evict` must not sleep, while `remove` may sleep.
- The cacheline alignment comment explains why `mmu_notifier` and the spinlock are colocated, guiding future structural changes.

## Risks
- Client code must initialize node refcounts and range fields correctly before insertion; the implementation assumes valid node state.
- Misusing `hfi1_mmu_rb_get_first()` without holding `handler->lock` violates the documented locking contract.
- Changing handler layout can affect the cacheline-placement assumption and contention behavior.

## Test and Build Signals
- Build signals are type compatibility with Linux MMU notifier and RB-tree APIs.
- Unit-style validation should cover callback locking assumptions, node lifetime through `kref`, and search/eviction behavior declared in this interface.
