# Research: sources/gcc/libsanitizer/asan/asan_stats.h

## Purpose
`asan_stats.h` declares the ASan statistics structures and APIs used to track allocator and memory-mapping activity on a per-thread and aggregated basis.

## Important APIs/data structures
- `struct AsanStats`
  - Counter fields for mallocs, frees, reallocs, mmap activity, large allocations, and `malloced_by_size[kNumberOfSizeClasses]`.
  - Constructors: `AsanStats(LinkerInitialized)` and default `AsanStats()`.
  - Methods: `Print()`, `Clear()`, `MergeFrom(const AsanStats *)`.
- `AsanStats &GetCurrentThreadStats()`
- `void FlushToDeadThreadStats(AsanStats *stats)`
- `struct AsanMallocStats`
  - `blocks_in_use`
  - `size_in_use`
  - `max_size_in_use`
  - `size_allocated`
- `void FillMallocStatistics(AsanMallocStats *malloc_stats)`

## Control flow
This is a declaration header, but its comments define the intended lifecycle: each `AsanThread` owns a non-thread-safe `AsanStats`, live threads update their local counters, and those counters are sometimes flushed into an accumulated pool for dead threads. `MergeFrom()` is designed around the invariant that the entire structure consists only of `uptr` fields, allowing raw array-style accumulation.

## Dependencies
- `asan_allocator.h` for `kNumberOfSizeClasses`.
- `asan_internal.h` for `uptr` and runtime support types.

## Integration points
- `AsanThread` embeds an `AsanStats` instance.
- `asan_stats.cpp` implements the aggregation logic declared here.
- External runtime/tooling queries use `AsanMallocStats` as the ABI-neutral summary structure.

## Risks
- The “uptr fields only” invariant is structural and easy to break during future maintenance; adding a non-`uptr` field would silently invalidate `MergeFrom()` assumptions.
- The header emphasizes that `AsanStats` is not thread-safe, so misuse outside per-thread ownership or protected aggregation would corrupt counters.

## Test/build signals
- The `COMPILER_CHECK`-style invariant is documented in comments rather than enforced here, so regression tests around stats merging are important.
- Any build or test querying allocator stats depends on these declarations remaining ABI-stable.
