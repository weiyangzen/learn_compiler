# Research: sources/llvm-project/libcxx/test/std/containers/associative/set/set.special/non_member_swap.pass.cpp

## Purpose
Tests member `std::set::swap`, including content exchange and allocator-aware variants.

## Important APIs/Data Structures
- Source size: 105 lines.
- Exercised API surface: `get_allocator`, `key_comp`, `swap`
- `std::set` with iterator, comparator, allocator, node-handle, and observer types as required by the specific test
- `test_allocator` helper for allocator identity/propagation probes
- Local declarations/concepts: `A`

## Control Flow
The test builds ordered sets from arrays or initializer lists, applies the target operation, and checks iterator positions, counts, sizes, ordering, allocator/comparator state, and duplicate behavior.
Observed helpers/entry points: `main`. Assertion profile: 20 runtime assertion/check calls and 0 `static_assert` checks.

## Dependencies
- Standard/library headers: <set>, <cassert>
- Local libc++ test helpers: test_macros.h, test_allocator.h, ../../../test_compare.h

## Integration Points
Feeds libc++ associative-container conformance for `<set>`; neighboring tests share allocator, iterator, comparison, and value-type utilities to cover the same tree implementation from different public APIs.

## Risks
- Tree ordering regressions may pass size checks but fail iterator position, bound lookup, comparator, or lexicographical comparison assertions.
- Allocator and comparator state are observable in many tests, so propagation or storage mistakes can regress only custom-helper instantiations.

## Test/Build Signals
- Expected signal is a `.pass.cpp` test that compiles, runs, and exits with all assertions satisfied.
