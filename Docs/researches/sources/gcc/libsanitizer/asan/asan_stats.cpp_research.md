# Research: sources/gcc/libsanitizer/asan/asan_stats.cpp

## Purpose
`asan_stats.cpp` implements runtime statistics collection and aggregation for AddressSanitizer allocations, frees, mmaps, and stack depot usage. It also exposes the public allocator-statistics hooks used by external tools and runtimes.

## Important APIs/data structures
- `AsanStats` methods:
  - `AsanStats::AsanStats()`
  - `Clear()`
  - `Print()`
  - `MergeFrom(const AsanStats *)`
- Aggregation globals:
  - `unknown_thread_stats`
  - `dead_threads_stats`
  - `max_malloced_memory`
  - `print_lock`, `dead_threads_stats_lock`
- Aggregation helpers:
  - `MergeThreadStats`
  - `GetAccumulatedStats`
  - `FlushToDeadThreadStats`
  - `FillMallocStatistics`
  - `GetCurrentThreadStats`
  - `PrintAccumulatedStats`
- Public interfaces:
  - `__sanitizer_get_current_allocated_bytes()`
  - `__sanitizer_get_heap_size()`
  - `__sanitizer_get_free_bytes()`
  - `__sanitizer_get_unmapped_bytes()`
  - `__asan_print_accumulated_stats()`

## Control flow
Each thread maintains its own `AsanStats`. When a summary is needed, `GetAccumulatedStats()` clears a temporary accumulator, walks the thread registry under lock, merges live-thread stats, adds unknown-thread stats, then adds stats flushed from dead threads. It also updates `max_malloced_memory` opportunistically based on the current aggregate.

When a thread exits, `FlushToDeadThreadStats()` merges that thread’s counters into the dead-thread accumulator and clears the thread-local copy. Printing goes through `PrintAccumulatedStats()`, which acquires a print lock, prints the merged allocator counters, stack depot stats, and internal allocator stats so concurrent reports do not interleave.

The public `__sanitizer_get_*` entry points rebuild an aggregate snapshot on demand and derive values such as currently allocated bytes or estimated free bytes with sanity clamps to tolerate racey counter updates.

## Dependencies
- `asan_interceptors.h` for `REAL(memset)` indirection used in `Clear()`.
- `asan_thread.h` and thread registry support for per-thread accumulation.
- `sanitizer_common` allocator interface, mutexes, and stack depot statistics.

## Integration points
- The allocator updates per-thread stats elsewhere in ASan; this file provides the aggregation and reporting layer.
- `__asan_print_accumulated_stats()` is called by `asan_rtl.cpp` in abort and `atexit` paths.
- `FillMallocStatistics()` supplies a cross-platform equivalent of macOS malloc statistics, allowing integration with platform tooling.

## Risks
- Aggregation is explicitly “not very accurate” for peak memory because `max_malloced_memory` is updated only when summaries are gathered.
- Counter snapshots are race-prone, so public `get_*` APIs may lag or temporarily produce inverted totals; the code clamps results to avoid nonsensical negatives.
- `Clear()` depends on intercepted `memset` being available through `REAL(memset)`, which makes early-init or interceptor-ordering issues visible here.

## Test/build signals
- Printing stack depot and internal allocator stats indicates this file is expected to participate in runtime diagnostics, not just internal accounting.
- Successful linkage of `__sanitizer_get_*` symbols is a compatibility signal for tooling that queries allocator stats.
- Thread lifecycle tests should validate flushing from live to dead-thread accumulators.
