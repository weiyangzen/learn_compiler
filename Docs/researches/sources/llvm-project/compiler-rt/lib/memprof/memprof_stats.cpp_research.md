# Research: sources/llvm-project/compiler-rt/lib/memprof/memprof_stats.cpp

## Purpose
Implements MemProf allocator/statistics aggregation and exported sanitizer heap-stat query functions. It tracks per-thread, dead-thread, unknown-thread, and accumulated allocator counters.

## Important APIs/Data Structures
Important APIs and data include `MemprofStats::Clear`, `Print`, `MergeFrom`, `FlushToDeadThreadStats`, `GetAccumulatedStats`, `PrintAccumulatedStats`, and exported functions `__sanitizer_get_current_allocated_bytes`, `__sanitizer_get_heap_size`, `__sanitizer_get_free_bytes`, `__sanitizer_get_unmapped_bytes`, and `__memprof_print_accumulated_stats`.

## Control Flow
The flow merges current thread stats, dead thread stats, and unknown thread stats under locks, prints malloc/free/mmap counters and per-size-class data, and answers allocator-interface queries from accumulated counters and allocator metadata.

## Dependencies
Depends on `memprof_stats.h`, allocator interfaces, thread registry callbacks, sanitizer mutexes, and size-class constants from the allocator configuration.

## Integration Points
Integrates with allocator map/unmap callbacks, allocation/deallocation accounting, thread teardown, `malloc_stats`, atexit reporting, and sanitizer allocator interface consumers.

## Risks
Risks include counter races, missing flush on thread exit, inaccurate current allocated bytes under concurrent activity, and lock ordering around print operations and dead-thread stats.

## Test/Build Signals
Build signals are exported sanitizer heap-stat symbols. Tests should allocate/free across live and dead threads, call malloc_stats and `__memprof_print_accumulated_stats`, and compare heap query results.

## Additional Notes
Additional notes: `GetCurrentThreadStats` falls back to `unknown_thread_stats` when no MemProf thread is registered, which covers early or unusual runtime paths. `PrintAccumulatedStats` also prints StackDepot statistics so profile overhead from stack storage is visible with allocator counters.
