# Research: sources/linux/mm/list_lru.c

## Purpose

`list_lru.c` implements the kernel's generic per-node LRU list infrastructure used by shrinkers. It provides fast add/delete/count/walk operations, optional memcg-aware partitioning, and reparenting when memory cgroups are destroyed. The abstraction gives caches a common way to expose reclaimable objects by NUMA node and, when enabled, by memory cgroup.

## Important APIs And Data Structures

- `struct list_lru` is the public owner object. It contains per-node `struct list_lru_node` storage, optional XArray-backed memcg state, a shrinker id, memcg-awareness flag, and registration list linkage.
- `struct list_lru_node` owns the root per-node `list_lru_one` plus an atomic total item counter for the node.
- `struct list_lru_one` contains the actual `list_head`, spinlock, and item count for a node or memcg/node pair.
- `struct list_lru_memcg` is allocated flexibly with one `list_lru_one` per NUMA node for a specific memcg id.
- Exported APIs include `list_lru_add()`, `list_lru_add_obj()`, `list_lru_del()`, `list_lru_del_obj()`, `list_lru_isolate()`, `list_lru_isolate_move()`, `list_lru_count_one()`, `list_lru_count_node()`, `list_lru_walk_one()`, `list_lru_walk_one_irq()`, `list_lru_walk_node()`, `__list_lru_init()`, and `list_lru_destroy()`.
- Memcg-only APIs include `memcg_reparent_list_lrus()` and `memcg_list_lru_alloc()`.

## Control Flow

Initialization starts in `__list_lru_init()`. It records the shrinker id when memcg is enabled, disables memcg awareness when kmem accounting is disabled, allocates one `list_lru_node` per NUMA node, initializes each root `list_lru_one`, initializes the optional XArray, and registers the LRU on the global `memcg_list_lrus` list if it is memcg-aware.

Adding an item through `list_lru_add()` locks the appropriate `list_lru_one`, checks that the item is not already linked, inserts it at the tail, increments local and per-node counts, and sets the shrinker bit when the list transitions from empty. `list_lru_add_obj()` derives the node from the object's page and, for memcg-aware LRUs, derives the memcg from the object address under RCU.

Deletion through `list_lru_del()` locks the same partition, removes a linked item with `list_del_init()`, decrements counts, and leaves already-empty items untouched. `list_lru_del_obj()` mirrors the object-derived routing used by add.

Walking is centralized in `__list_lru_walk_one()`. It locks one partition, iterates safely over list entries, decrements the caller's `nr_to_walk` before invoking the isolate callback, then interprets the callback's `enum lru_status`: remove and decrement counts, rotate to tail, skip, stop, or restart if the callback dropped the lock. `list_lru_walk_node()` first walks the root node list, then iterates memcg XArray entries for memcg-aware LRUs until the walk budget is exhausted.

Memcg allocation is lazy. `memcg_list_lru_alloc()` ensures a `list_lru_memcg` exists for the target cgroup and all missing ancestors, using XArray locking and `css_is_dying()` checks to avoid publishing state for dead cgroups. When a memcg is destroyed, `memcg_reparent_list_lrus()` removes its XArray entry from every registered LRU and moves each per-node list into the parent memcg's list, marking the old list with `LONG_MIN` so racing add/delete paths can detect reparenting and retry or bail out.

## Dependencies

The file depends on kernel list primitives, spinlocks, mutexes, XArray, RCU, NUMA node iteration, slab allocation, shrinker bits, and memory cgroup APIs. It includes `slab.h` and `internal.h` from the local MM implementation. `CONFIG_MEMCG` selects the more complex memcg-aware path; without it, helper functions collapse to node-only operations.

## Integration Points

- Shrinker implementations use list LRU APIs to keep reclaimable objects discoverable by node and memcg.
- `set_shrinker_bit()` integrates list transitions with memcg/node shrinker wakeups.
- Memory cgroup lifecycle code calls `memcg_list_lru_alloc()` when a cache starts using a memcg and `memcg_reparent_list_lrus()` when a cgroup dies.
- Object-level helpers route items by `virt_to_page()`, `page_to_nid()`, and `mem_cgroup_from_virt()`, so slab-backed objects can be added without callers explicitly carrying node and memcg.

## Risks

- The caller must ensure memcg lifetime for explicit `list_lru_add()` and `list_lru_del()` calls. Violating that contract can route operations to freed or reparented state.
- Reparenting races are handled by setting `nr_items` to `LONG_MIN`; all lock paths must preserve the convention that this marks a dead partition.
- Walk callbacks may drop the list lock. Callback status values must be correct, because `LRU_RETRY`, `LRU_REMOVED_RETRY`, and `LRU_STOP` alter traversal and locking assumptions.
- Counts are split between per-partition `nr_items` and per-node atomic totals. Missing one update causes shrinker accounting drift.
- IRQ and non-IRQ locking variants share the same implementation; callers must pick the variant that matches their execution context.

## Test And Build Signals

- Build coverage should include both `CONFIG_MEMCG=y` and `CONFIG_MEMCG=n`, plus lockdep-enabled builds to exercise per-LRU lock class assignment.
- Functional checks should add, duplicate-add, delete, duplicate-delete, isolate, rotate, stop, and retry through callbacks while verifying `list_lru_count_one()` and `list_lru_count_node()`.
- Memcg tests should allocate per-cgroup LRU state, destroy a cgroup with populated lists, verify reparented items move to the parent, and verify operations racing with reparenting do not touch dead lists.
- Shrinker tests should confirm the shrinker bit is set on empty-to-nonempty transitions and that `nr_to_walk` bounds walks even with repeated retry statuses.
