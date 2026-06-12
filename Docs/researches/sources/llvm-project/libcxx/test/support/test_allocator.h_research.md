# Research: sources/llvm-project/libcxx/test/support/test_allocator.h

## Purpose
Defines stateful allocator fixtures for testing allocator-aware container semantics, propagation, exception safety, construction hooks, and allocation limits.

## Important APIs/Data Structures
Key types include `test_allocator_statistics`, `test_allocator<T>`, `test_allocator<void>`, `other_allocator<T>`, `Tag_X`, `TaggingAllocator<T>`, `limited_alloc_handle`, `limited_allocator<T, N>`, and `SocccAllocator<T>`.

## Control Flow
`test_allocator` records live instances, allocations, constructed/destroyed elements, copies, moves, conversions, and optional throwing after a configured count. `TaggingAllocator` constructs `Tag_X` through a private tag. `limited_allocator` shares a handle that throws when outstanding allocation exceeds a maximum. `SocccAllocator` increments provenance through `select_on_container_copy_construction`.

## Dependencies
Uses allocator, memory, type traits, utility, C library limits/allocation headers, assertions, and `test_macros.h`.

## Integration Points
Heavily used by vector/list/string/map/container adaptor tests to validate allocator propagation, equality, copy construction, move construction, destruction, and exception paths.

## Risks
Statistics must be cleared only when no allocator instances are live. The thread-unsafe shared pointer is deliberately not safe for concurrent tests. Throwing behavior depends on `TEST_THROW` and exception configuration.

## Test/Build Signals
Downstream tests inspect counters, assert no leaks, check allocator identity, and verify thrown `std::bad_alloc` behavior under allocation pressure.
