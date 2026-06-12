# Research: sources/llvm-project/libcxx/test/support/test_transparent_unordered.h

## Purpose
Supplies test utilities for heterogeneous lookup in unordered containers with transparent hash/equality objects.

## Important APIs/Data Structures
StoredType<T>, SearchedType<T>, hash_impl, transparent_hash, non_transparent_hash, transparent_hash_final, transparent_equal_final, unord_set_type, unord_map_type, and test_* lookup helpers for find/count/contains/equal_range.

## Control Flow
SearchedType converts to StoredType while incrementing a conversion counter. Transparent lookup tests assert no conversion; non-transparent lookup tests assert one conversion per lookup operation.

## Dependencies
Depends on test_macros.h, is_transparent.h, <cassert>, std::equal_to<>, std::distance, and unordered container APIs supplied by tests.

## Integration Points
Used by unordered_set/unordered_map tests to verify C++20 heterogeneous lookup overload dispatch with transparent hash and equality, including final functor types.

## Risks
Counter-based tests can give false signals if containers copy test objects unexpectedly. The file is gated to TEST_STD_VER > 17, so older standard tests see no declarations.

## Test/Build Signals
Runtime assert failures indicate wrong overload selection. Compile signals include absence of C++20 contains or heterogeneous overloads.
