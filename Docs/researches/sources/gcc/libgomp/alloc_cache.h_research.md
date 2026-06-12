# Research: sources/gcc/libgomp/alloc_cache.h

## Purpose
This header implements a small lock-based cache of reusable allocations, intended to avoid repeated allocation churn for a modest number of long-lived runtime buffers.

## Important APIs/Data Structures
`struct alloc_cache_node` stores a mutex, a cached allocation pointer, its size, and a next link. `struct alloc_cache` owns an atomic head pointer, and the main helpers are `init_alloc_cache`, `alloc_cache_try_find`, `alloc_cache_add_taken_node`, `release_alloc_cache_node`, and `destroy_alloc_cache_node`.

## Control Flow
Lookups linearly scan the linked list, skip undersized nodes, and use `pthread_mutex_trylock` to claim a free node without blocking. New nodes are created in the taken state and pushed onto the head with an atomic compare-exchange loop.

## Dependencies
It depends on C11 atomics, `pthread_mutex_t`, and libc allocation. There is no dependency on the rest of libgomp beyond the inclusion boundary.

## Integration Points
This header is designed to be embedded directly into users of the cache rather than compiled separately. Its comments indicate expected cache size is roughly proportional to concurrent kernels, which matches accelerator-side resource reuse.

## Risks
The current design is a single unsorted bucket, so lookup cost grows linearly with cache population. Callers also must pair node acquisition and release correctly, because the cache itself does not reclaim leaked locks or allocations.

## Test/Build Signals
Signals include successful atomic and pthread builds, reuse of adequately sized cached allocations, and correct destruction ordering when a cache is torn down.
