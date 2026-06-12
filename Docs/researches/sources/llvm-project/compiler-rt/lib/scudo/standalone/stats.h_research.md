# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/stats.h

## Purpose
`stats.h` defines Scudo's lightweight memory accounting counters for allocated, free, and mapped bytes, with local per-thread counters and global aggregation.

## Important APIs and Data Structures
`StatType` enumerates `StatAllocated`, `StatFree`, `StatMapped`, and `StatCount`. `LocalStats` owns an atomic counter array plus intrusive list links and exposes `init`, `add`, `sub`, `set`, and `get`. `GlobalStats` inherits `LocalStats`, owns a mutex-protected list of linked local stats, and adds `link`, `unlink`, aggregate `get`, and lock/disable helpers.

## Control Flow
Allocator components update `LocalStats` with relaxed load/store operations. Threads link their local stats into `GlobalStats`; unlinking removes the local stats and folds their current values into the global base counters. Aggregate `get` locks the list, sums base and linked local counters, and clamps negative signed interpretations to zero.

## Dependencies
The file depends on atomic helpers, intrusive lists, mutexes, thread annotations, and `string.h`.

## Integration Points
Primary local caches, no-cache adapters, and secondary allocators update stats. Combined allocator stats can call `GlobalStats::get` and print the aggregated values.

## Risks
Stats are explicitly approximate under concurrent updates because add/sub are implemented with relaxed load and store rather than atomic read-modify-write. This is acceptable for diagnostics but not for enforcing limits. Intrusive list membership must be paired correctly by `link` and `unlink`.

## Test and Build Signals
Stats unit tests and allocator tests exercise aggregation. Debug checks in `LocalStats::init` verify counters start at zero.
