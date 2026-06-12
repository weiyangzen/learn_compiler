# Research: sources/llvm-project/libcxx/test/support/increasing_allocator.h

## Purpose
Defines allocators that intentionally allocate at least a requested minimum, a fixed minimum, or the next power of two to test capacity behavior such as `shrink_to_fit`.

## Important APIs/data structures
`increasing_allocator<T>` stores `min_elements`, supports allocator rebinding, and in C++23 implements `allocate_at_least` that increases the minimum by 1000 after each call. `min_size_allocator<MinAllocSize, T>` allocates at least `MinAllocSize` elements. `pow2_allocator<T>` rounds each allocation request up to the next power of two.

## Control flow
Allocation paths compare the requested element count to the allocator policy, adjust the count upward when needed, then allocate with `std::allocator` or global `operator new`. Deallocation delegates to the matching allocator/free path and ignores the adjusted size where appropriate.

## Dependencies
Uses `<cstddef>`, `<limits>`, `<memory>`, and `test_macros.h`.

## Integration points
Used by vector, `vector<bool>`, and `basic_string` tests to verify that capacity-sensitive operations do not accidentally grow allocations under unusual allocator policies.

## Risks
`increasing_allocator::allocate` does not enforce `min_elements`; only `allocate_at_least` does. `pow2_allocator` assumes count arithmetic does not overflow when rounded.

## Test/build signals
Capacity assertions after allocation, growth, and shrink operations are the main signal. C++23 tests can additionally observe `allocate_at_least` behavior.
