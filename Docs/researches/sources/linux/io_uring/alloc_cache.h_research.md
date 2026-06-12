# Research: sources/linux/io_uring/alloc_cache.h

## Purpose
`alloc_cache.h` defines the inline fast path for io_uring's simple object allocation cache.

## Important APIs/Data Structures
It defines `IO_ALLOC_CACHE_MAX`, declares non-inline cache functions, and provides `io_alloc_cache_put()`, `io_alloc_cache_get()`, `io_cache_alloc()`, and `io_cache_free()`. The helpers operate on `struct io_alloc_cache` from `io_uring_types.h`.

## Control Flow
`io_alloc_cache_put()` poisons objects for KASAN and stores them if below the cache limit. `io_alloc_cache_get()` pops an object, unpoisons it under KASAN, and optionally clears initial bytes. `io_cache_alloc()` tries the cache before `kmalloc()`, while `io_cache_free()` caches or `kvfree()`s the object.

## Dependencies
The header depends on io_uring types and KASAN mempool hooks. Non-inline functions are implemented in `alloc_cache.c`.

## Integration Points
Callers include per-context caches such as the futex wait cache. The helpers provide a uniform pattern for avoiding allocation churn in hot io_uring paths.

## Risks
Pointer lifetimes are manual: cached objects must not be referenced after `io_cache_free()`. KASAN poisoning makes misuse more visible but also requires correct unpoison and zeroing behavior. `kvfree()` fallback must be compatible with object allocation.

## Test/Build Signals
KASAN-enabled builds are the strongest validation for poison/unpoison paths. Normal builds validate inline API use by cache clients.
