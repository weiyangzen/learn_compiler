# Research: sources/llvm-project/libcxx/test/libcxx/containers/associative/map/abi.compile.pass.cpp

## Purpose
Pins `std::map` ABI layout and compressed-pair behavior across allocators, comparators, pointer sizes, and compiler differences.

## Important APIs/Data Structures
Defines small-pointer allocators, final allocators, `common_base_allocator`, `map_alloc`, `user_struct`, and comparator marker types `AlignedLess`, `FinalLess`, and `NonEmptyLess`. Also checks `std::__map_value_compare` emptiness.

## Control Flow
All checks are `static_assert`s split on 64-bit versus 32-bit `size_t`, with GCC-specific expected sizes for a known compiler issue.

## Dependencies
Includes `<cstdint>`, `<map>`, allocator test headers, and `test_macros.h`; unsupported when compressed-pair padding ABI is disabled.

## Integration Points
Integrates public `std::map` object layout with allocator and comparator storage implementation details, including `[[no_unique_address]]` interactions.

## Risks
ABI tests are intentionally brittle: any real layout change, compiler no-unique-address behavior change, or ABI macro change requires deliberate review.

## Test/Build Signals
Compile-only static assertions on `sizeof` and `TEST_ALIGNOF` are the signal.
