# Research: sources/gcc/libstdc++-v3/include/ext/mt_allocator.h

## Purpose
This header implements `__mt_alloc`, a multithread-aware pooled allocator that caches fixed-size blocks in power-of-two bins and, when threading is enabled, maintains per-thread freelists plus a global pool.

## Important APIs/Data Structures
- `__pool_base::_Tune`: runtime-configurable pool policy, including alignment, max cached bytes, minimum bin size, chunk size, thread count, freelist headroom, and `GLIBCXX_FORCE_NEW`.
- `__pool<false>` and `__pool<true>`: single-threaded and threaded pool implementations.
- Policy layers:
  - `__common_pool_policy`
  - `__per_type_pool_policy`
  - `__common_pool_base` / `__per_type_pool_base`
- `__mt_alloc_base<_Tp>`: common allocator boilerplate.
- `__mt_alloc<_Tp, _Poolp>`: public allocator wrapper.

## Control Flow
- Pool initialization is lazy and guarded by plain statics or `__gthread_once`, depending on thread support.
- `allocate(n)` first rejects oversize requests, bypasses the pool for over-aligned types, ensures the pool is initialized, and then decides whether the request exceeds the tunable threshold. Large requests go straight to `operator new`.
- Small requests are rounded into a bin via the pool's bin map, then the allocator tries to pop a block from the current thread's freelist without locking. If none exists, `_M_reserve_block` obtains a new block from the pool, potentially moving ownership across freelists.
- `deallocate(p, n)` mirrors the routing: over-aligned objects go to aligned delete, large objects go to `operator delete`, and pooled objects return through `_M_reclaim_block`.
- The threaded pool tracks free/used counts per thread and can trim excess per-thread freelist capacity back into the global pool based on `_M_freelist_headroom`.

## Dependencies
- `<ext/atomicity.h>` for low-level atomic support.
- `<bits/gthr.h>` transitively through pool/thread primitives.
- `<new>`, `<cstdlib>`, `<bits/new_throw.h>`, `<bits/move.h>`, and `<type_traits>`.

## Integration Points
- Exposed as a GNU extension allocator suitable for standard containers.
- Uses policy templates so users or internals can choose shared pools or per-type pools.
- Interacts with process environment through `GLIBCXX_FORCE_NEW`, allowing runtime disabling of pooling.

## Risks
- The allocator is complex and highly tunable; correctness depends on pool initialization, bin mapping, freelist accounting, and thread-id lifecycle all staying consistent.
- Threaded mode uses backend thread keys and per-thread bookkeeping, which can be sensitive to platform threading behavior.
- Large/over-aligned bypasses mean one allocator instance can route to fundamentally different backends depending on request shape.
- Tuning defaults trade memory reuse against fragmentation and contention; bad changes can hurt performance badly without obvious functional failures.

## Test/Build Signals
- Threaded and non-threaded specializations are materially different and both need coverage.
- `GLIBCXX_FORCE_NEW` is an explicit runtime switch that should be tested because it disables the pool path.
- Good signals include small-object reuse, large-object bypass, per-thread freelist behavior, and over-aligned-type routing.
