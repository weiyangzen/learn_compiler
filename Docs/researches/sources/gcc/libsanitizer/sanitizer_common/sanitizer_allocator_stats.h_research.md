# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_allocator_stats.h

## Purpose
Defines lightweight allocator accounting used to track allocated and mapped bytes per thread and to aggregate those counters globally with minimal contention.

## Important APIs/Data Structures
- `enum AllocatorStat`: currently `AllocatorStatAllocated` and `AllocatorStatMapped`.
- `AllocatorStatCounters`: raw array form used for snapshots.
- `AllocatorStats`: per-thread or per-cache counter holder with atomic increments, decrements, stores, and loads.
- `AllocatorGlobalStats`: intrusive list head plus aggregation logic for all registered `AllocatorStats` instances.
- Private linkage fields `next_` and `prev_` inside `AllocatorStats` make each stats object a node in a doubly linked ring managed by `AllocatorGlobalStats`.

## Control Flow
`AllocatorStats::Init` zeroes the structure. `Add`, `Sub`, `Set`, and `Get` use relaxed atomics because exact synchronization with allocation data structures is not required. `AllocatorGlobalStats::Register` lazily initializes the ring and inserts a stats node under `mu_`. `Unregister` unlinks the node and folds its current counters into the global head so totals survive thread teardown. `Get` walks the ring under lock, sums every node into a caller-provided array, and clamps negative values to zero in case racing updates produce transient signed underflow when interpreted as `sptr`.

## Dependencies
- Must be included from `sanitizer_allocator.h`.
- Uses `atomic_uintptr_t` operations from `sanitizer_atomic`.
- Uses `SpinMutexLock` and `StaticSpinMutex` from sanitizer synchronization support.
- Uses `internal_memset` for zeroing.

## Integration Points
Allocator frontends embed `AllocatorStats` into thread-local caches, while global allocator state owns an `AllocatorGlobalStats` to publish combined counters. Secondary allocators such as `LargeMmapAllocator` update these counters as part of allocate/deallocate paths.

## Risks
- Relaxed atomics make the counters approximate under concurrency; they are suitable for telemetry, not strict auditing.
- Registration/unregistration must be paired correctly. Double-unregister or using a stats object after unlinking would corrupt the intrusive list.
- Negative-clamp behavior in `Get` hides counter underflow symptoms instead of surfacing them directly.

## Test/Build Signals
Useful tests include multi-threaded register/unregister cycles, aggregate counter snapshots after thread teardown, and allocator integration tests that verify allocated/mapped byte totals move in the expected direction. Successful builds also confirm the intrusive friendship between `AllocatorStats` and `AllocatorGlobalStats`.
