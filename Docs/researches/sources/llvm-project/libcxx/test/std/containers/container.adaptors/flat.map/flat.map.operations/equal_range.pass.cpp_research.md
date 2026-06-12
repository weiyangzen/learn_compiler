# Research: sources/llvm-project/libcxx/test/std/containers/container.adaptors/flat.map/flat.map.operations/equal_range.pass.cpp

## Purpose
Verifies non-heterogeneous `flat_map::equal_range` lookup semantics for mutable and const maps where applicable.

## Important APIs/Data Structures
Main API is mutable and const `equal_range(const key_type&)` returning iterator pairs. The test instantiates `std::flat_map<Key, Value, Compare, KeyContainer, ValueContainer>` over several backing containers and uses `ASSERT_SAME_TYPE` when the operation has a specified return type.

## Control Flow
The templated test builds a five-element map and asserts lower/upper interval positions for found and absent keys. Operations that depend on ordering run both `std::less` and `std::greater`; simpler membership tests also clear the map or check const access. The top-level matrix covers vector, deque outside constexpr, `MinSequenceContainer`, and min-allocator vectors.

## Dependencies
Depends on `<flat_map>`, assertions, `<deque>`, `<functional>`, utilities, `MinSequenceContainer`, `test_macros.h`, and `min_allocator.h`.

## Integration Points
Exercises the public `std::flat_map` adaptor against libc++'s separated key/value storage model, iterator facade, comparator plumbing, and constexpr test matrix. The test guards lookup algorithms over the sorted key container and iterator facade.

## Risks
Risks include off-by-one iterator positions, using ascending-order assumptions under `std::greater`, returning non-const iterators from const overloads, or treating a unique map as though duplicate counts are possible.

## Test/Build Signals
Lit disables C++03 through C++20, so this is a C++23-and-later libc++ conformance test; most runtime tests also run as `static_assert(test())` when `TEST_STD_VER >= 26`.
