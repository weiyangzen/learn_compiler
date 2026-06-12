# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_allocator_stats.h

## Purpose

This header implements allocator statistics tracking for sanitizer allocators. It records allocated and mapped byte counters per cache/thread and aggregates them globally.

## Important APIs/Data Structures

`AllocatorStat` defines `AllocatorStatAllocated`, `AllocatorStatMapped`, and `AllocatorStatCount`. `AllocatorStatCounters` is an array of `uptr` counters. `AllocatorStats` wraps relaxed atomic counters with `Init`, `Add`, `Sub`, `Set`, and `Get`. `AllocatorGlobalStats` extends it with a spin-protected intrusive list of registered `AllocatorStats` objects and methods `Init`, `Register`, `Unregister`, and aggregate `Get`.

## Control Flow

Thread or cache-local stats update atomically during allocation, deallocation, mapping, and unmapping. Registration inserts a stats object into the global circular list. Unregistration removes it and folds its current values into the global object's own counters. Aggregate `Get` locks the list, sums the root object and registered stats objects, then clamps negative signed interpretations to zero.

## Dependencies

The header is included by `sanitizer_allocator.h` and depends on `internal_memset`, sanitizer atomics, `StaticSpinMutex`, `SpinMutexLock`, and core integer types.

## Integration Points

Primary and secondary allocators update these counters, local caches own per-thread `AllocatorStats`, and allocator interface queries consume global totals to answer memory-usage APIs.

## Risks

Counters use relaxed atomics because exact synchronization is not required, so snapshots are approximate under concurrency. The intrusive registration list must be balanced; forgetting to unregister a destroyed cache would leave dangling list nodes. Subtraction can temporarily underflow in unsigned form, so aggregate clamping is important.

## Test/Build Signals

Useful signals are allocator stats tests, thread-cache creation/destruction tests, allocation/free accounting tests, and sanitizer interface tests querying current allocated and mapped memory while worker threads allocate.
