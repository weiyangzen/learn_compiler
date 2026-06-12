# Research: sources/gcc/libstdc++-v3/src/c++98/pool_allocator.cc

## Purpose
This file implements the classic SGI-style `__gnu_cxx::__pool_alloc` backing store used for small-object pooled allocation.

## Important APIs/Data Structures
- `__pool_alloc_base::_M_get_free_list`
- `_M_get_mutex`
- `_M_allocate_chunk`
- `_M_refill`
- Static storage `_S_free_list`, `_S_start_free`, `_S_end_free`, `_S_heap_size`
- Internal free-list node `_Obj`

## Control Flow
Allocation flow:
1. `_M_get_free_list()` maps a byte size to the correct aligned freelist bucket.
2. `_M_allocate_chunk()` tries to satisfy a batch allocation from the current arena remainder.
3. If the remainder is too small, leftover bytes are returned to an appropriate freelist.
4. It then requests a larger chunk from `operator new`, or scavenges a larger freelist on `bad_alloc`.
5. `_M_refill()` carves a chunk into up to 20 objects, returns one, and chains the rest onto the freelist.

## Dependencies
- `<bits/c++config.h>`
- `<cstdlib>`
- `<ext/pool_allocator.h>`
- Anonymous-namespace mutex helper for synchronization

## Integration Points
- Provides the backing implementation for `__pool_alloc<char>` and `__pool_alloc<wchar_t>`.
- Exposed to extension users via `<ext/pool_allocator.h>`.

## Risks
- Shared global arena state means allocator behavior is process-global for this type family.
- Scavenging larger freelists on `bad_alloc` is pragmatic but can create non-obvious cross-size interactions.
- Thread-safety depends on higher-level locking discipline around the base allocator operations.

## Test/Build Signals
- Explicit instantiations for `char` and `wchar_t` are emitted here.
- Useful tests include small-object churn, refill behavior, fragmentation scenarios, and exhaustion fallback paths.
