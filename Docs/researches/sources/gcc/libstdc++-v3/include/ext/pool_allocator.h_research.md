# Research: sources/gcc/libstdc++-v3/include/ext/pool_allocator.h

## Purpose
This header defines `__pool_alloc`, a small-object allocator backed by shared free lists and a global pool. It is designed to reduce allocation overhead for small fixed-size requests while falling back to global `operator new` for large blocks or forced-new mode.

## Important APIs/data structures
- `__pool_alloc_base` with free-list constants, `_Obj` union nodes, global pool state, `_M_get_free_list`, `_M_refill`, and `_M_allocate_chunk`.
- `template<typename _Tp> class __pool_alloc`
- Public allocator API: `allocate`, `deallocate`, `construct`, `destroy`, `max_size`, and `rebind`.
- Static `_S_force_new` toggles pool bypass behavior.

## Control flow
`allocate` computes byte size, rejects oversize requests, handles over-aligned types with aligned new, lazily reads `GLIBCXX_FORCE_NEW`, then either allocates directly or pops a node from the appropriate free list under a mutex. Empty free lists trigger `_M_refill`, which in turn consumes memory from the shared chunk allocator. `deallocate` returns small blocks to the free list or uses `operator delete` for large/aligned cases.

## Dependencies
It depends on low-level libstdc++ support such as `ext/atomicity.h`, `ext/concurrence.h`, `bits/new_throw.h`, `bits/move.h`, and standard allocation headers. The missing base-function definitions are expected elsewhere in libstdc++.

## Integration points
This allocator is intended for direct use in standard containers or extension containers via the usual allocator interface. Its behavior is global per process because the free-list arrays and heap chunk state are static.

## Risks
The design uses a single shared lock, so contention can be significant in multithreaded workloads. Small-object pooling also means memory can remain cached in free lists rather than returning to the system. Environment-driven `GLIBCXX_FORCE_NEW` changes semantics globally, which can complicate reproducibility and debugging.

## Test/build signals
Important signals are small-block reuse, large-block fallback, aligned-allocation branches, and behavior under `GLIBCXX_FORCE_NEW`. Because core refill/chunk functions are outside this header, integration tests should exercise real container workloads and concurrent allocation patterns rather than only compile checks.
