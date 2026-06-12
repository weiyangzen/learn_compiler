# Research: sources/linux/drivers/base/regmap/regcache.c

## Purpose
This file is the regcache core. It initializes the chosen cache backend, owns cache-default handling, drives cache-to-hardware synchronization, and exposes generic cache policy controls such as cache-only, cache-bypass, and dirty marking.

## Important APIs/data structures
The central abstractions are `map->cache_type`, `map->cache_ops`, `map->reg_defaults`, `map->reg_defaults_raw`, `map->cache_dirty`, `map->no_sync_defaults`, and the backend table `cache_types[]`.

Major APIs are `regcache_init()`, `regcache_exit()`, `regcache_read()`, `regcache_write()`, `regcache_sync()`, `regcache_sync_region()`, `regcache_drop_region()`, `regcache_cache_only()`, `regcache_cache_bypass()`, `regcache_mark_dirty()`, `regcache_lookup_reg()`, `regcache_sync_val()`, and `regcache_sync_block()`.

## Control flow
Initialization validates the configured defaults, resolves the backend from `cache_type`, copies explicit register defaults when supplied, or derives cacheable defaults from raw default data and readable/nonvolatile policy. If necessary it reads hardware defaults back through `regcache_hw_init()` before asking the backend to populate its storage.

Read and write operations mostly delegate to the backend while filtering out volatile registers. Synchronization starts by preserving the previous bypass state, optionally applying register patches directly to hardware, then either calling a backend-specific `sync()` or the generic `regcache_default_sync()`. After syncing, it rewrites paging selector registers from `range_tree` because cache-bypassed paging may have left cached and hardware selector state divergent.

Block sync supports two strategies. `regcache_sync_block_single()` writes one register at a time. `regcache_sync_block_raw()` detects contiguous runs that still need sync and uses `_regmap_raw_write()` when the transport supports it.

## Dependencies
This file depends on `internal.h`, backend `regcache_ops` implementations, sort and binary-search helpers, trace hooks in local `trace.h`, and the regmap core write functions.

## Integration points
Every regmap instance with caching enabled flows through this file. Backend implementations rely on it for policy and generic sync helpers, while the main regmap core relies on it to switch behavior during suspend, reset, or cache-only phases. Drivers often interact only indirectly through public regmap APIs like `regcache_mark_dirty()` and `regcache_cache_only()`.

## Risks
The file has to reconcile several sources of truth: hardware state, explicit defaults, raw defaults, runtime cache writes, and optional patch tables. `no_sync_defaults` is particularly important because it decides whether default-valued registers can be skipped during sync. Mismanaging `cache_bypass` or `cache_only` would either lose hardware updates or poison the cache.

## Test/build signals
Good validation targets are initialization from explicit defaults versus hardware readback, `REGCACHE_NONE` behavior, dirty-mark driven full sync after reset, region-limited sync, drop-region invalidation, and raw-write coalescing versus single-write fallback.
