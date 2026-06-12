# Research: sources/llvm-project/libcxx/src/memory_resource.cpp

## Purpose
This file implements the runtime for `<memory_resource>`: the `std::pmr::memory_resource` base destructor, singleton resources for new/delete and null allocation, the process default resource, `unsynchronized_pool_resource`, and `monotonic_buffer_resource`.

## Important APIs/data structures
Important exported APIs are `pmr::new_delete_resource()`, `pmr::null_memory_resource()`, `pmr::get_default_resource()`, `pmr::set_default_resource()`, and the virtual allocation hooks for pool and monotonic resources. Internal structures include `ResourceInitHelper`, `__new_delete_memory_resource_imp`, `__null_memory_resource_imp`, `unsynchronized_pool_resource::__adhoc_pool`, `unsynchronized_pool_resource::__fixed_pool`, fixed-pool `__chunk_footer` and `__vacancy_header`, and monotonic buffer chunk footers.

## Control flow
Singleton resources are constructed in static storage via `ResourceInitHelper`. The default memory resource is stored atomically when `<atomic>` is available, guarded by a mutex when only threads are available, or stored directly in no-thread builds. `unsynchronized_pool_resource::do_allocate` selects a fixed pool for small sufficiently aligned requests, lazily creates fixed pools, reuses vacancy-list entries, or grows chunks by roughly 25 percent up to configured limits. Large or over-aligned allocations use the adhoc pool. `do_deallocate` returns fixed blocks to vacancy lists or removes adhoc chunks. `monotonic_buffer_resource::do_allocate` first tries the initial buffer, then the latest upstream chunk, then allocates a larger new chunk and bumps down from the end with alignment.

## Dependencies
The file depends on `<memory_resource>`, `<memory>`, `<cstddef>`, optional `<atomic>` or `<mutex>`, libc++ allocation helpers, assertions, and `memory_resource_init_helper.h` for initialization priority. It relies on upstream `memory_resource` contracts and aligned allocation availability.

## Integration points
All PMR containers and allocators route through these resource objects when using default, pool, synchronized pool, or monotonic allocation strategies. `new_delete_resource` bridges PMR with the global new/delete allocation path. `set_default_resource` is process-global state used by default-constructed `polymorphic_allocator`.

## Risks
Pool math is sensitive to overflow, alignment, chunk footer placement, and byte/block conversions. Deallocating with wrong size/alignment can poison fixed-pool vacancy lists or trigger assertion-only diagnostics. The default-resource singleton must be initialized before other static PMR users and remain ABI-stable. The unsynchronized pool has no internal locking; users must not share it concurrently without external synchronization. Monotonic allocation never frees individual allocations, so chunk growth policy affects memory retention.

## Test/build signals
Signals include PMR allocator tests for zero-sized allocation, over-aligned allocation, default resource swapping, null resource throwing, pool option clamping, fixed-pool reuse, adhoc deallocation, monotonic initial-buffer behavior, release cleanup, no-atomic/no-thread builds, and sanitized builds for overflow and invalid deallocation assertions.
