# Research: sources/llvm-project/libcxx/test/libcxx/containers/container.adaptors/flat.multimap/assert.sorted_equivalent.pass.cpp

## Purpose
Checks debug hardening for `std::flat_multimap` APIs that accept `std::sorted_equivalent` input but receive unsorted keys.

## Important APIs/Data Structures
Uses flat_multimap constructors from containers, iterator ranges, initializer lists, allocator/comparator overloads, `insert(std::sorted_equivalent, ...)`, and `replace`.

## Control Flow
The test enumerates unsorted inputs, including duplicate-equivalent sequences that become invalid only when order decreases, and expects assertions for each overload.

## Dependencies
Includes `<flat_map>`, `<functional>`, `<initializer_list>`, `<memory>`, `<utility>`, `<vector>`, and `check_assertion.h`. Requires C++23, debug hardening, and Unix assertion support.

## Integration Points
Integrates flat_multimap sorted-equivalent tag preconditions with debug validation.

## Risks
It checks unsortedness, not duplicate rejection, because equivalent duplicate keys are valid for multimap. Message text is pinned.

## Test/Build Signals
Every negative case must abort with `Key container is not sorted`.
