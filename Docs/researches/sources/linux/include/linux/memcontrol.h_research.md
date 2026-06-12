# Research: sources/linux/include/linux/memcontrol.h

## Purpose
Declares memory cgroup accounting, charging, reclaim, LRU, socket, writeback, slab/object, zswap, and legacy memcg1 interfaces. It is the main header connecting cgroup memory policy to core MM and subsystem accounting.

## Important APIs/Data Structures
- `struct mem_cgroup`, `struct obj_cgroup`, per-node/percpu vmstat structures, reclaim iterators, thresholds, and writeback foreign-page tracking state define memcg state.
- Charge APIs include `mem_cgroup_charge()`, hugetlb/swapin charge helpers, uncharge/migrate/replace helpers, and kmem/object charge paths.
- Lookup/lifetime helpers include folio/page/object-to-memcg accessors, `mem_cgroup_from_task/mm/current/folio`, refcount helpers, ID mapping, and iterator APIs.
- LRU helpers map memcgs and folios to `struct lruvec` and provide locking/relocking helpers.
- Stats/events APIs modify and read memcg/lruvec state, flush stats, and count VM events.
- Optional sections cover writeback domains, socket memory pressure/charging, shrinker bitmaps, BPF/kmem static keys, zswap accounting, and memcg1 OOM/soft-limit/swap hooks.
- When `CONFIG_MEMCG` or feature configs are disabled, many APIs become no-op or root/default stubs.

## Control Flow
Allocation paths charge folios or kernel objects to a memcg, reclaim paths use protection and LRU state, and uncharge/migration paths transfer or release accounting. Subsystems report events and stats, while cgroup lifecycle code iterates and refcounts memcgs. Config gates replace this flow with stubs when memory cgroups are disabled.

## Dependencies
Depends on cgroup core, MM page/folio/lruvec structures, vmstat items, percpu refs, CSS IDs, writeback, networking sockets, shrinkers, static keys, zswap, NUMA nodemasks, and legacy memcg1 options.

## Integration Points
Integrates process memory limits, page reclaim, slab accounting, network memory, writeback attribution, zswap, OOM handling, and userspace cgroup memory files. It is a high-traffic interface between MM and many subsystems.

## Risks
Charging and uncharging must be balanced across migration, split, swap, and error paths. Accessors often encode flags in low pointer bits, so misuse can corrupt object/folio metadata. Locking around lruvecs and memcg lifetime is subtle. Disabled-config stubs can hide missing coverage if only one config is built.

## Test/Build Signals
Build signals require `CONFIG_MEMCG`, kmem, socket, writeback, zswap, and memcg1 matrix coverage. Runtime validation should cover cgroup limits, high/min/low protection, OOM grouping, stats flushing, reclaim behavior, slab/object accounting, socket pressure, writeback ownership, and migration/split charge preservation.
