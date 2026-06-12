# Research: sources/linux/drivers/md/bcache/stats.c

## Purpose
`stats.c` implements bcache cache-hit/miss/bypass/collision/sector accounting and exposes total plus rolling-window statistics through sysfs kobjects.

## Important APIs/Data Structures
- Uses `struct cache_stat_collector` for atomic event counters.
- Uses `struct cache_stats` for exported, left-shifted counters and rescale state.
- Uses `struct cache_accounting` for the collector, total/five-minute/hour/day kobjects, closure, timer, and closing flag.
- Public functions: `bch_cache_accounting_init()`, `bch_cache_accounting_add_kobjs()`, `bch_cache_accounting_clear()`, `bch_cache_accounting_destroy()`, `bch_mark_cache_accounting()`, `bch_mark_cache_miss_collision()`, and `bch_mark_sectors_bypassed()`.
- Sysfs attributes include hits, misses, bypass hits/misses, hit ratio, miss collisions, and bypassed bytes.

## Control Flow
- Request paths increment atomic collector counters cheaply through the mark functions.
- A timer fires every `accounting_delay`, atomically moves collector values into total and rolling stats shifted left by 16, rescales rolling windows with EWMA weights, and re-arms itself unless closing.
- Sysfs show reads `struct cache_stats`, shifts values down, computes hit ratio safely, and formats bypassed sectors as bytes.
- Destroy drops kobjects, sets closing, deletes the timer synchronously, and returns the closure when the timer was active.

## Dependencies
- Internal headers: `bcache.h`, `stats.h`, `btree.h`, and `sysfs.h`.
- Uses sysfs helper macros (`read_attribute`, `SHOW`, `STORE`, `KTYPE`, `ATTRIBUTE_GROUPS`), kernel timers, closures, atomics, and EWMA helpers.
- Converts `struct bcache_device` to `struct cached_dev` for per-device accounting.

## Integration Points
- `request.c` calls accounting mark functions for reads, replacement collisions, and bypassed sectors.
- Cache-set and cached-device initialization create accounting objects and add kobjects under sysfs parents.
- Userspace reads the resulting stats under `stats_total`, `stats_five_minute`, `stats_hour`, and `stats_day`.

## Risks
- `bch_mark_cache_accounting()` assumes the `bcache_device` is a cached device; flash-only devices would not be valid for that container conversion.
- Rolling counters are shifted and decayed; sysfs consumers must treat them as approximate rates/windows rather than exact recent counts.
- Destroy ordering depends on timer deletion and closure return; incorrect lifetime handling could leave timer callbacks touching freed accounting structures.
- `STORE(bch_stats)` accepts writes but only returns size, so clear/reset behavior is handled elsewhere by explicit clear functions.

## Test/Build Signals
- Build coverage validates sysfs macro expansion and kobject type setup.
- Runtime tests should confirm counters increase for cache hits, misses, bypass hits/misses, miss collisions, and bypassed sectors.
- Long-running tests can confirm five-minute/hour/day rescaling and safe teardown while the timer is active.
