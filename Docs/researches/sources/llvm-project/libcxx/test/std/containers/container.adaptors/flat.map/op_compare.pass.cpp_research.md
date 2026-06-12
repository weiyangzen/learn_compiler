# Research: sources/llvm-project/libcxx/test/std/containers/container.adaptors/flat.map/op_compare.pass.cpp

## Purpose
Tests `flat_map` equality and three-way comparison semantics, including comparator independence and partial ordering with NaN values.

## Important APIs/Data Structures
Important APIs are friend `operator==` and `operator<=>`. It uses `testComparisons`, `testComparisonsComplete`, `AssertComparisonsReturnBool`, `std::lexicographical_compare_three_way`, and maps with `std::less`, `std::greater`, and a custom strong-order comparator.

## Control Flow
The templated test compares maps with equal, prefix, key-different, and mapped-different contents under normal and reversed key comparators. Additional blocks check partial ordering when keys or mapped values are `double` NaN and prove comparisons use `value_type` native ordering rather than the map comparator.

## Dependencies
Depends on comparison test helpers, `<compare>`, `<limits>`, flat_map, vector/deque/minimal containers, allocators, and libc++ test macros.

## Integration Points
This integrates `flat_map` with C++20 comparison requirements and the iterator/value facade used for lexicographical comparison.

## Risks
Risks include mistakenly comparing raw key containers only, applying `key_comp` to relational operators, mishandling reversed internal order, or collapsing unordered partial comparisons to ordered results.

## Test/Build Signals
Lit disables C++03 through C++20, so this is a C++23-and-later libc++ conformance test; most runtime tests also run as `static_assert(test())` when `TEST_STD_VER >= 26`.
