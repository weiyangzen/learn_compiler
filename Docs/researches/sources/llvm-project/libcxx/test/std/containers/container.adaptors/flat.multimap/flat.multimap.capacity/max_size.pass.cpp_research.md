# Research: sources/llvm-project/libcxx/test/std/containers/container.adaptors/flat.multimap/flat.multimap.capacity/max_size.pass.cpp

## Purpose
Tests `flat_multimap::max_size()` as the minimum feasible maximum across key and mapped containers and `difference_type` limits.

## Important APIs/Data Structures
Important APIs are `max_size()`, `C::size_type`, `C::difference_type`, `limited_allocator`, and `alloc_max_size`. The test builds maps with asymmetric key/value allocator limits and unlimited allocators.

## Control Flow
Each block constructs a const map, verifies `max_size()` is `noexcept` and returns `C::size_type`, then asserts it is bounded by the smaller allocator limit or by `numeric_limits<difference_type>::max()` for very large allocators/default allocators.

## Dependencies
Depends on `<flat_map>`, allocator test utilities, `<limits>`, vectors, deque includes, and test macros.

## Integration Points
Exercises `std::flat_multimap`'s public API over its split key/value storage while preserving equivalent-key groups. The result must account for both underlying containers because keys and values are stored separately but must remain same-length.

## Risks
Risks include using only the key container maximum, ignoring signed difference limits, or returning implementation-specific larger values that cannot be represented by iterators.

## Test/Build Signals
Lit disables C++03 through C++20, so this is a C++23-and-later libc++ conformance test; most runtime tests also run as `static_assert(test())` when `TEST_STD_VER >= 26`.
