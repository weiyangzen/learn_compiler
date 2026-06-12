# Research: sources/llvm-project/libcxx/test/libcxx/containers/associative/unord.map/abi.compile.pass.cpp

## Purpose
Pins `std::unordered_map` ABI layout and alignment for allocator, hash, equality, and compressed-pair storage choices.

## Important APIs/Data Structures
Defines small-pointer allocators, final allocators, `common_base_allocator`, a `std::unordered_map` allocator alias, and `user_struct`. It checks hash/equality wrapper emptiness and final/non-empty hash/equality combinations.

## Control Flow
All coverage is by `static_assert`, split for 64-bit and 32-bit `size_t`, with GCC-specific expected sizes for known compiler no-unique-address behavior.

## Dependencies
Includes unordered container headers, allocator test helpers, and `test_macros.h`. Unsupported with unordered size-type ABI fix, no compressed-pair padding, or bounded unique_ptr ABI because those change layout.

## Integration Points
Connects `std::unordered_map` public object layout to libc++ internal storage of buckets, allocator, hash, and equality objects.

## Risks
ABI-layout assertions are brittle by design and must change only with intentional ABI decisions. Platform, compiler, and ABI macro differences are explicitly gated.

## Test/Build Signals
`sizeof` and `TEST_ALIGNOF` static assertions provide the compile-only signal.
