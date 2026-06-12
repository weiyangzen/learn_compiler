# Research: sources/linux/drivers/iommu/iova.c

## Purpose

This file implements the generic IOVA allocator used by IOMMU DMA code to manage ranges of I/O virtual page frame numbers. It provides an rb-tree backed allocator for arbitrary ranges, reservation helpers, domain lifetime management, and a fast per-CPU magazine cache for small recently freed ranges.

## Important APIs/Data Structures

- `init_iova_domain()`, `put_iova_domain()`, `iova_cache_get()`, and `iova_cache_put()` manage allocator domain and slab-cache lifetime.
- `alloc_iova()`, `alloc_iova_fast()`, `free_iova()`, `free_iova_fast()`, `__free_iova()`, `find_iova()`, and `reserve_iova()` are the externally visible allocation, lookup, free, and reservation APIs.
- `struct iova_domain` owns the rb-tree, anchor node, cached search node, start and 32-bit PFN limits, flush queue state, and optional rcaches.
- `struct iova` is the rb-tree node containing `pfn_lo` and `pfn_hi`.
- `struct iova_magazine`, `struct iova_cpu_rcache`, and `struct iova_rcache` implement the fast-path cache with per-CPU `loaded`/`prev` magazines and a global depot.

## Control Flow

Initialization inserts an anchor node at `IOVA_ANCHOR` and resets allocation hints. Slow allocation uses `__alloc_and_insert_iova_range()`, walking the rb-tree backwards from a cached node below `limit_pfn`, selecting a high-aligned gap, inserting the new node, and updating the cached node. Failed low-32-bit allocations update `max32_alloc_size` to avoid repeated searches until a free below the 32-bit limit resets it.

`alloc_iova_fast()` first tries `iova_rcache_get()` for power-of-two cacheable sizes and falls back to `alloc_iova()`. `free_iova_fast()` returns suitable ranges to the rcache with `iova_rcache_insert()` and otherwise frees them through the rb-tree. Cache insertions push PFNs into per-CPU magazines; when both per-CPU magazines are full, a new magazine is allocated and the old one moves to the depot. Cache gets pop from the loaded magazine, swap from `prev`, or refill from the depot. Delayed depot work drains excess global cached PFNs back to the rb-tree.

Reservations use `reserve_iova()` to merge or create rb-tree entries around the requested PFN span. Teardown removes CPU hotplug state, frees per-CPU magazines, depot magazines, rb-tree ranges, and kmem caches.

## Dependencies

The implementation depends on Linux rb-trees, spinlocks, mutexes, per-CPU allocation, delayed work, CPU hotplug callbacks, kmem caches, and exported IOVA types from `linux/iova.h`. It uses `kmem_cache_create()`, `rb_insert_color()`, `raw_cpu_ptr()`, `cpuhp_state_add_instance_nocalls()`, and kernel bit helpers.

## Integration Points

IOMMU DMA implementations use this allocator to reserve and recycle DMA-visible IOVA space. The exported symbols are consumed outside this file by common DMA/IOMMU mapping code and drivers that need explicit IOVA management. CPU hotplug integration drains per-CPU rcaches for dead CPUs so cached PFNs are not stranded.

## Risks

The allocator is lock-sensitive: rb-tree operations use `iova_rbtree_lock`, while rcache paths use per-CPU and depot locks. Incorrect locking would corrupt the allocator or leak PFNs. The fast cache only handles size classes below `IOVA_RANGE_CACHE_MAX_SIZE`, so callers must tolerate fallback behavior. The `max32_alloc_size` hint can suppress searches below the 32-bit limit until reset on free, so missed reset paths would cause avoidable allocation failures.

## Test/Build Signals

Build coverage requires `CONFIG_IOMMU_IOVA` or users that compile this common IOMMU allocator. Useful runtime signals are successful DMA map/unmap churn, CPU hotplug without IOVA leaks, absence of TLB/cache-related allocation failures, and no lockdep reports around rcache or rb-tree operations.
