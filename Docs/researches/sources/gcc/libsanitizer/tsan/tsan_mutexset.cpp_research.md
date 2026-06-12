# Research: sources/gcc/libsanitizer/tsan/tsan_mutexset.cpp

## Purpose
This file implements `MutexSet`, the compact per-thread container that records which mutexes a thread currently holds for deadlock detection and reporting contexts.

## Important APIs/Data Structures
- `MutexSet::Desc` entries track `addr`, `stack_id`, sequence number, recursive `count`, and whether the lock is held for write.
- `MutexSet` operations: constructor, `Reset`, `AddAddr`, `DelAddr`, `RemovePos`, `Size`, `Get`.
- `DynamicMutexSet` allocates a heap-backed `MutexSet` with `New<MutexSet>()` and frees it through `DestroyAndFree`.

## Control Flow
- `AddAddr` first searches for an existing lock by address; repeated acquisition increments the recursion count and refreshes the recency sequence.
- If the fixed-size set overflows, the oldest descriptor by sequence number is dropped before inserting the new one.
- `DelAddr` decrements the recursion count unless forced destruction is requested, removing the entry only when the count reaches zero or destroy is true.
- `RemovePos` compacts by swapping in the last entry rather than preserving order.

## Dependencies
- `sanitizer_placement_new.h` for construction helpers.
- Runtime allocation helpers and assertions from `tsan_rtl.h`.

## Integration Points
- Thread state keeps a `MutexSet` to support reporting paths such as “mutex held in wrong context”.
- `DynamicMutexSet` provides a non-stack allocation path because the structure is considered too large for stack use.

## Risks
- The set intentionally loses old entries on overflow, so diagnostics are approximate when a thread holds more than `kMaxSize` mutexes.
- Entry order is not stable because deletions swap with the tail; callers must treat it as an unordered bag.

## Test/Build Signals
- The implementation is small and deterministic, so correctness testing likely focuses on recursion counts, overflow eviction, and destroy behavior.

