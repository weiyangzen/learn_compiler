# Research: sources/linux/drivers/md/bcache/stats.h

## Purpose
`stats.h` declares bcache cache-accounting structures and the APIs used to initialize, expose, clear, destroy, and mark cache statistics.

## Important APIs/Data Structures
- `struct cache_stat_collector` holds atomic counters for hits, misses, bypass hits/misses, miss collisions, and bypassed sectors.
- `struct cache_stats` holds a sysfs kobject, exported counters, and rescale counter for one time window.
- `struct cache_accounting` combines a closure, timer, closing flag, collector, and total/five-minute/hour/day `cache_stats`.
- Declares lifecycle functions for initialization, sysfs kobject addition, clearing, and destruction.
- Declares mark functions for hit/miss accounting, miss collision accounting, and bypassed-sector accounting.

## Control Flow
- The header establishes the data model: request paths update `collector`, timer code transfers collector values into windowed `cache_stats`, and sysfs exposes those windows.
- Lifecycle functions are implemented in `stats.c` and expected to be called by cache-set/cached-device setup and teardown.

## Dependencies
- Uses kernel `kobject`, `closure`, `timer_list`, and `atomic_t`.
- Forward declares `struct cache_set`, `struct cached_dev`, and `struct bcache_device` to keep the header independent of full core definitions.

## Integration Points
- `request.c` records cache behavior through the mark APIs.
- Cache-set and cached-device structures embed `struct cache_accounting`.
- Sysfs setup code uses `bch_cache_accounting_add_kobjs()` to expose windows under device/cache-set parents.

## Risks
- Callers must initialize accounting before marking stats or adding kobjects.
- Callers must destroy accounting only after request paths can no longer mark counters.
- The collector and exported counters represent sectors for bypassed data; display code converts to bytes.

## Test/Build Signals
- Compile coverage validates embedding and function declarations across bcache core, request, and sysfs code.
- Runtime signals are visible sysfs stats and changing counters under request workloads.
