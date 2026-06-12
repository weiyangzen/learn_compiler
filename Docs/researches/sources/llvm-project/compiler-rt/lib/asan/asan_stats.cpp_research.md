# Research: sources/llvm-project/compiler-rt/lib/asan/asan_stats.cpp

## Purpose
`asan_stats.cpp` implements ASan allocation and mapping statistics aggregation, printing, and public sanitizer allocator-stat query functions.

## Important APIs/Data Structures
- `AsanStats::Clear()`, `Print()`, and `MergeFrom()` operate on per-thread stats.
- `unknown_thread_stats` records allocations before a current ASan thread is known.
- `dead_threads_stats` accumulates stats flushed from exited threads.
- `max_malloced_memory` tracks an approximate high-water mark.
- Public interfaces include `__sanitizer_get_current_allocated_bytes()`, `__sanitizer_get_heap_size()`, `__sanitizer_get_free_bytes()`, `__sanitizer_get_unmapped_bytes()`, and `__asan_print_accumulated_stats()`.

## Control Flow
`GetAccumulatedStats()` clears a temporary stats object, locks the thread registry, merges live thread stats, merges unknown-thread stats, then merges dead-thread stats under its lock. Query functions derive current allocated bytes, heap size, or free bytes from that snapshot and clamp racy negative results to zero. `PrintAccumulatedStats()` serializes printing, emits ASan stats, StackDepot stats, and internal allocator stats.

## Dependencies
The file depends on ASan interceptors for `REAL(memset)`, ASan thread registry, allocator interface constants, sanitizer mutexes, and StackDepot stats.

## Integration Points
- `AsanThread::Destroy()` calls `FlushToDeadThreadStats()`.
- Allocator code updates `GetCurrentThreadStats()`.
- `asan_rtl.cpp`, memory profiling, and report code call `__asan_print_accumulated_stats()` when flags request stats.
- External sanitizer allocator APIs expose process-level heap counters.

## Risks
- Stats are intentionally racy and approximate; comments note missed peaks and clamping for inconsistent snapshots.
- `AsanStats` must remain composed only of `uptr` fields because `MergeFrom()` treats it as an array.
- Printing uses a lock to avoid mixed output but accumulation still reads live thread counters that may change.

## Test/Build Signals
- Tests should cover live-thread, dead-thread, and unknown-thread stat aggregation.
- Public query functions should return sane nonnegative values during concurrent allocation/free activity.
- Report and exit-stat tests should include StackDepot and internal allocator stats output.
