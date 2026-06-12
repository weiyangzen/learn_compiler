# Research: sources/linux/include/linux/shrinker.h

## Purpose
`shrinker.h` defines the kernel shrinker interface used by memory reclaim to pressure subsystem caches. It models reclaim context, shrinker registration state, memcg-aware deferred work bookkeeping, reference management, and optional debugfs naming.

## Important APIs/data structures
- `struct shrink_control` passes reclaim context to callbacks: `gfp_mask`, NUMA node ID, requested scan count, actual scanned count, and current memory cgroup.
- `struct shrinker` stores `count_objects` and `scan_objects` callbacks, batch/seeks tuning, flags, refcount/completion/RCU lifecycle fields, private data, internal list node, optional memcg ID, optional debugfs state, and per-node deferred counters.
- `struct shrinker_info_unit` and `struct shrinker_info` track memcg-aware shrinker bitmaps and deferred counts.
- Return sentinels are `SHRINK_STOP` and `SHRINK_EMPTY`.
- Public functions are `shrinker_alloc()`, `shrinker_register()`, `shrinker_free()`, `shrinker_try_get()`, `shrinker_put()`, and optional `shrinker_debugfs_rename()`.
- User flags include `SHRINKER_NUMA_AWARE`, `SHRINKER_MEMCG_AWARE`, and `SHRINKER_NONSLAB`.

## Control flow
A subsystem allocates a shrinker, fills callbacks and tuning fields, registers it, and frees it when the cache is torn down. During reclaim, the VM calls `count_objects()` to estimate freeable items and `scan_objects()` to reclaim up to `nr_to_scan`. Reference helpers allow lookup users to pin shrinkers while unregistration waits for refcount release and RCU cleanup.

## Dependencies
The header includes atomic, type, refcount, and completion definitions. It conditionally references memory cgroups, debugfs dentries, RCU, and list structures through kernel contexts and configuration.

## Integration points
Shrinkers connect filesystem, slab-like, and subsystem caches to global, NUMA, and memcg reclaim. Debug builds integrate with debugfs for shrinker names and entries.

## Risks
`count_objects()` must not perform deadlock checks that should instead be reflected through deferred scanning. `scan_objects()` must return `SHRINK_STOP` when progress is blocked by potential deadlock. Refcount and completion fields are part of asynchronous unregistration; misuse can lead to use-after-free. `SHRINKER_NONSLAB` currently only makes sense with memcg-aware shrinkers.

## Test/build signals
Build signals include `CONFIG_MEMCG` and `CONFIG_SHRINKER_DEBUG`. Runtime signals include reclaim invoking callbacks under memory pressure, memcg-aware deferred accounting, NUMA-aware node selection, correct stop/empty behavior, debugfs rename behavior, and safe unregister while lookups hold references.
