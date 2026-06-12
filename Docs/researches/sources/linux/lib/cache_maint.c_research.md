# Research: sources/linux/lib/cache_maint.c

## Purpose
`cache_maint.c` implements a small framework for registering memory-system cache coherency maintenance providers and invoking them to invalidate physical memory regions.

## Important APIs and Data Structures
- Public APIs: `_cache_coherency_ops_instance_alloc()`, `cache_coherency_ops_instance_register()`, `cache_coherency_ops_instance_unregister()`, `cache_coherency_ops_instance_put()`, `cpu_cache_invalidate_memregion()`, and `cpu_cache_has_invalidate_memregion()`.
- Global registry: `cache_ops_instance_list` protected by `cache_ops_instance_list_lock`.
- Provider state: `struct cache_coherency_ops_inst` and `struct cache_coherency_ops`.
- Invalidation parameters: `struct cc_inval_params`.

## Control Flow
Providers allocate an instance with required `wbinv` operation, register it on the global list, and later unregister/put it. Invalidation takes the read semaphore, calls each provider's `wbinv()` with the target region, then calls each provider's optional `done()` to wait for completion.

## Dependencies
The file depends on cache coherency headers, krefs, lists, rwsems, memregion types, slab allocation, cleanup guards, and export namespaces.

## Integration Points
Device memory and platform cache-maintenance drivers register provider instances. Consumers call `cpu_cache_invalidate_memregion()` through the `DEVMEM` namespace and can probe availability with `cpu_cache_has_invalidate_memregion()`.

## Risks
- `cpu_cache_has_invalidate_memregion()` is documented as racing with removal and should only be used for optimization/debug decisions.
- Provider callbacks run under the registry read semaphore; they must avoid unregister deadlocks.
- Registration does not reject duplicate instances.
- A single provider failure aborts the whole invalidation sequence.

## Test/Build Signals
- Build providers importing the `CACHE_COHERENCY` namespace and consumers importing `DEVMEM`.
- Tests should register multiple fake providers, verify callback order, failure propagation, optional `done()`, unregister behavior, and kref release.
