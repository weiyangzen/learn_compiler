# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_allocator.cpp

## Purpose
This file implements the sanitizer runtime’s internal allocation services. It lazily constructs the global internal allocator, exposes `InternalAlloc`/`InternalFree` style APIs, provides a low-level bump allocator for metadata objects, and tracks global OOM/null/RSS-limit state.

## Important APIs/data structures
- `internal_allocator()` lazily constructs a singleton `InternalAllocator` in static storage.
- `InternalAlloc`, `InternalRealloc`, `InternalReallocArray`, `InternalCalloc`, and `InternalFree` are the public runtime allocation helpers.
- `LowLevelAllocator::Allocate()` mmaps coarse-grained slabs and serves bump-pointer allocations.
- `allocator_out_of_memory`, `allocator_may_return_null`, and `rss_limit_exceeded` are the key global state flags.

## Control flow
The singleton allocator uses double-checked atomic initialization guarded by `internal_alloc_init_mu`. Calls without an explicit cache borrow the process-wide `internal_allocator_cache` under `internal_allocator_cache_mu`; calls with a cache bypass that lock. OOM and overflow checks report fatal diagnostics and call `Die()`, while the low-level allocator grows by mapping a new slab when the current bump region is exhausted.

## Dependencies
It depends on allocator checks, internal allocator type aliases, atomics, platform helpers, and generic sanitizer reporting/common utilities.

## Integration points
Many other sanitizer subsystems use `InternalAlloc` instead of libc allocation, including the dlsym bootstrap allocator and thread-context allocation in this same work item. The low-level allocator is especially important for objects that must be created before the main allocator is fully available.

## Risks
The process-wide cache path serializes on a spin mutex and can become contended under heavy internal allocation. `LowLevelAllocator` never frees memory, which is acceptable for runtime metadata but can surprise tests that expect reuse. The fatal OOM behavior means callers must opt into nullable semantics deliberately elsewhere.

## Test/build signals
This file is explicitly compiled into `libsanitizer_common.la`. The diagnostic strings reference `SanitizerToolName`, and the overflow checks in `InternalReallocArray`/`InternalCalloc` are concrete runtime behaviors that should be covered by allocator tests.
