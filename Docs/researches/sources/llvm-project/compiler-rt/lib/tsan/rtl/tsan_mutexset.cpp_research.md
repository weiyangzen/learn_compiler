# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_mutexset.cpp

## Purpose
This file implements `MutexSet`, the compact per-thread record of mutexes currently held by a thread. TSan uses it for diagnostics such as reports that include held mutexes and checks that no mutexes are held in forbidden contexts.

## Important APIs/Data Structures
Implemented methods are `MutexSet::Reset`, `AddAddr`, `DelAddr`, `RemovePos`, `Size`, `Get`, plus `DynamicMutexSet` construction/destruction. `MutexSet::Desc` entries store mutex address, acquisition stack id, sequence number, recursion/reference count, and whether the lock is write-mode.

## Control Flow
`Reset` clears the whole set. `AddAddr` first looks for an existing address and increments its count and recency sequence. For a new address, it evicts the oldest descriptor when the fixed capacity is full, then appends a new descriptor. `DelAddr` decrements the count or removes immediately on destroy. `RemovePos` replaces a removed entry with the last entry. `DynamicMutexSet` heap-allocates a `MutexSet` through TSan internal allocation helpers.

## Dependencies
It includes `tsan_mutexset.h`, sanitizer placement-new support, and `tsan_rtl.h` for internal memory helpers and allocation templates.

## Integration Points
Thread state owns a `MutexSet` to track held locks. `tsan_interface_ann.cpp` reads it in `__tsan_check_no_mutexes_held` and report generation to include mutex details. Mutex modeling code in the RTL updates it during lock/unlock operations.

## Risks
The set is intentionally capped at 16 entries and drops the oldest on overflow, so reports may omit locks in code with many held mutexes. Removal by swapping with the last entry changes ordering except for explicit sequence tracking. Incorrect count handling would distort recursive/reentrant lock state.

## Test/Build Signals
Tests should cover add/delete, recursive counts, destroy removal, overflow eviction of the oldest descriptor, `Get` bounds checks, and report paths that list held mutexes. Go builds use header-only no-op implementations instead.
