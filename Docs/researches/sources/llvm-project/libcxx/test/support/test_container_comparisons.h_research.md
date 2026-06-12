# Research: sources/llvm-project/libcxx/test/support/test_container_comparisons.h

## Purpose
Provides reusable C++20 spaceship-comparison test matrices for standard sequence containers, container adaptors, ordered maps, and ordered sets.

## Important APIs/Data Structures
Top-level helpers are `test_sequence_container_spaceship`, `test_sequence_container_adaptor_spaceship`, `test_ordered_map_container_spaceship`, and `test_ordered_set_container_spaceship`. They use comparison fixtures from `test_comparisons.h` and `test_allocator`.

## Control Flow
Each helper creates empty, equal, lexicographically less, greater, shorter, longer, and unordered cases. Ordered container helpers also test `std::less` and `std::greater`, duplicate-key cases, and allocator variation.

## Dependencies
Includes `<functional>`, `<set>`, `test_allocator.h`, and `test_comparisons.h`.

## Integration Points
Included by individual container comparison tests so they can instantiate a common matrix for `vector`, `list`, `deque`, `queue`, `stack`, maps, sets, and multisets.

## Risks
The unordered `PartialOrder` cases differ between `set` and `multiset` because set ordering suppresses some unordered-value behavior. Template signatures assume standard container parameter ordering.

## Test/Build Signals
Static concept assertions and runtime `assert(testOrder(...))` calls validate comparison category and semantics.
