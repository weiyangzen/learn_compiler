# Research: sources/llvm-project/compiler-rt/lib/asan/asan_stats.h

## Purpose
`asan_stats.h` declares ASan's internal allocation statistics structures and aggregation helpers.

## Important APIs/Data Structures
- `AsanStats` tracks malloc/free/realloc/mmap counters, byte totals, large allocations, redzone bytes, and per-size-class malloc counts.
- `AsanStats(LinkerInitialized)` supports global stat objects without runtime clearing.
- `GetCurrentThreadStats()` returns the current thread's stats or unknown-thread stats.
- `FlushToDeadThreadStats()` merges exited-thread stats into the accumulated bucket.
- `AsanMallocStats` is a cross-platform malloc-statistics summary with blocks, current size, max size, and allocated mapping size.
- `FillMallocStatistics()` fills `AsanMallocStats`.

## Control Flow
Allocator paths update the current thread's `AsanStats`. Thread destruction flushes those counters to global dead-thread stats. Query and print paths merge live, unknown, and dead stats to present process-level counters.

## Dependencies
The header depends on ASan allocator constants such as `kNumberOfSizeClasses` and ASan internal integer/types.

## Integration Points
- `AsanThread` embeds an `AsanStats` object for per-thread accounting.
- Allocator and reporting code consume these declarations to update and print stats.
- macOS-compatible malloc statistics can be served through `AsanMallocStats`.

## Risks
- The struct layout invariant is explicit: fields must be `uptr` only because merging is raw word-wise addition.
- The stats API is not thread-safe at the individual `AsanStats` level; synchronization happens at aggregation points.

## Test/Build Signals
- Compile-time review should reject adding non-`uptr` fields to `AsanStats`.
- Allocation tests should verify per-size-class and byte counters change as expected.
- Thread-exit tests should confirm stats survive after `AsanThread` destruction.
