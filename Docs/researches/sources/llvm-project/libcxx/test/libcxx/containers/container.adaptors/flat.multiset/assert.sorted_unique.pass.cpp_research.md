# Research: sources/llvm-project/libcxx/test/libcxx/containers/container.adaptors/flat.multiset/assert.sorted_unique.pass.cpp

## Purpose
Checks debug hardening for `std::flat_multiset` APIs using `std::sorted_equivalent` when the provided key container is not sorted.

## Important APIs/Data Structures
Uses `std::flat_multiset<int>` constructors from containers, iterator ranges, initializer lists, allocator/comparator overloads, `insert(std::sorted_equivalent, ...)`, and `replace`.

## Control Flow
Each negative case supplies unsorted key sequences and expects `TEST_LIBCPP_ASSERT_FAILURE` with the sortedness message.

## Dependencies
Includes `<flat_set>`, `<functional>`, `<initializer_list>`, `<memory>`, `<utility>`, `<vector>`, and `check_assertion.h`. Requires C++23, debug hardening, and Unix assertion support.

## Integration Points
Integrates flat_multiset sorted-equivalent precondition checking with debug-mode validation.

## Risks
The filename says sorted_unique, but the tested multiset API uses `std::sorted_equivalent`. Message text and hardening mode are part of expected behavior.

## Test/Build Signals
Runtime assertion failures must report `Key container is not sorted`.
