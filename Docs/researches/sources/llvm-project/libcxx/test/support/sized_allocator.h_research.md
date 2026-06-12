# Research: sources/llvm-project/libcxx/test/support/sized_allocator.h

## Purpose
Defines an allocator with configurable `size_type` and `difference_type` for testing generic code that performs allocator-size arithmetic.

## Important APIs/Data Structures
`sized_allocator<T, Size, Difference>` exposes `value_type`, custom `size_type`, custom `difference_type`, and `propagate_on_container_swap`.

## Control Flow
`allocate` checks requested count against `max_size`, throws `std::bad_array_new_length` through `TEST_THROW` when exceeded, and delegates to `std::allocator`. `deallocate` casts the custom size back to `std::size_t`.

## Dependencies
Uses `<cstddef>`, `<limits>`, `<memory>`, `<new>`, and `test_macros.h`.

## Integration Points
Container tests use it to verify support for narrow or unusual allocator size types and equality based on stored allocator data.

## Risks
The allocator can expose truncation or signedness bugs in container implementations. `TEST_THROW` behavior depends on exception configuration.

## Test/Build Signals
Downstream tests should exercise allocation limits, swap propagation, and allocator equality.
