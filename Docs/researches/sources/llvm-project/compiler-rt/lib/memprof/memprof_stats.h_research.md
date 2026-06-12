# Research: sources/llvm-project/compiler-rt/lib/memprof/memprof_stats.h

## Purpose
Declares MemProf allocator statistics storage and helpers. It tracks counts and byte totals for allocation, free, mmap, munmap, realloc, and size-class activity.

## Important APIs/Data Structures
Important structures and APIs include `struct MemprofStats`, fields such as `mallocs`, `frees`, `malloced`, `freed`, `mmaped`, `munmaped`, `malloced_by_size`, `Clear`, `Print`, `MergeFrom`, and `FlushToDeadThreadStats`.

## Control Flow
The control-flow contract is that allocator paths update the current thread's stats, thread teardown flushes stats into dead-thread totals, and reporting code merges snapshots for printing or exported queries.

## Dependencies
Depends on sanitizer common definitions, allocator size-class count, and MemProf thread stats accessors. It is implemented in `memprof_stats.cpp`.

## Integration Points
Integrates allocator callbacks, runtime atexit stats, malloc_stats interception, and sanitizer heap-stat APIs.

## Risks
Risks include field additions not reflected in `Clear`, `Print`, or `MergeFrom`, and counter overflow in long-running processes. Per-size-class arrays must match allocator size-class count.

## Test/Build Signals
Build signals are successful use from allocator and stats implementation. Tests should verify every field is cleared, merged, and printed consistently.

## Additional Notes
Additional notes: The struct is documented as all-`uptr` because `MergeFrom` treats the object as a flat array of counters. Adding any non-`uptr` field would silently corrupt aggregation unless the merge implementation changed too.
