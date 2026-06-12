# Research: sources/linux/include/linux/mempool.h

## Purpose
Declares the kernel memory pool API for guaranteed forward-progress allocations under memory pressure. Mempools preallocate a minimum number of elements and wrap caller-provided alloc/free functions.

## Important APIs/Data Structures
- `mempool_alloc_t` and `mempool_free_t` define element allocator/free callbacks.
- `struct mempool` tracks lock, minimum size, current available elements, element array, wait queue, callbacks, and pool-private data.
- Init/create/destroy APIs include node-aware and profiling-aware variants.
- Allocation APIs include single, bulk, and preallocated-element allocation, plus corresponding free helpers.
- Convenience wrappers create slab, kmalloc, and page pools.

## Control Flow
Callers initialize or create a pool with a minimum reserve. Normal allocations try the underlying allocator first and fall back to preallocated reserves if needed; frees replenish the reserve and wake waiters. Resize adjusts the guaranteed minimum.

## Dependencies
Includes wait queues, spinlocks, slab/page allocation context, GFP flags, and allocation-profiling wrappers.

## Integration Points
Used by block, filesystem, and memory-reclaim-sensitive code where allocation failure could deadlock progress. Convenience callbacks integrate with slab caches, `kmalloc`, and page allocator orders.

## Risks
Mempools are not general caches; too-small reserves can still stall progress, while too-large reserves waste memory. Free callbacks must match allocation callbacks exactly. Allocating with flags that can recurse into the same pool user can still deadlock if not designed carefully.

## Test/Build Signals
Build signals include users of slab/kmalloc/page pool wrappers. Runtime validation should cover saturation, wait/wakeup behavior, resize, bulk allocation/free, allocation under injected failures, and destruction with all elements returned.
