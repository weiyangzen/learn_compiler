# Research: sources/linux/include/linux/list_lru.h

## Purpose
Declares generic per-node and optional memcg-aware LRU infrastructure used by shrinkers and slab-like caches. It abstracts add/delete/count/walk operations over internally sharded LRU sublists.

## Important APIs/Data Structures
`enum lru_status` communicates isolate callback outcomes: removed, retry, rotate, skip, stop, and related states. `struct list_lru_one` holds a list, item count, and spinlock. `struct list_lru_node` tracks per-NUMA-node global LRU state. `struct list_lru` stores the node array and, under `CONFIG_MEMCG`, cgroup registration state and an xarray. Public APIs include `list_lru_init`, `list_lru_init_memcg`, `list_lru_add`, `list_lru_del`, `list_lru_count*`, `list_lru_walk*`, and shrinker helpers.

## Control Flow
Callers initialize the LRU, add or delete embedded `list_head` items with the same NUMA and memcg identity, and pass a `list_lru_walk_cb` during reclaim. The callback runs under the sublist lock and returns `enum lru_status` to direct remove, rotate, skip, retry, or stop behavior.

## Dependencies
Includes `list.h`, `nodemask.h`, `shrinker.h`, and `xarray.h`; references `struct mem_cgroup` and optional lockdep keys.

## Integration Points
Directly integrates with shrinkers via `struct shrink_control`, with NUMA through `for_each_node_state`, and with memory cgroups through memcg allocation/reparenting helpers.

## Risks
Items may only rely on already-on-list checks if they belong to the same LRU and same sublist identity. Callback code may drop locks only when it returns with the lock held as documented. Memcg lifetime must be protected by RCU or CSS references.

## Test/Build Signals
Build coverage depends on shrinker and memcg configurations. Runtime signals include accurate shrink counts, absence of negative item counts except documented reparenting windows, and correct reclaim progress under memory pressure.
