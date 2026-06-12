# Research: sources/llvm-project/libcxx/test/std/containers/associative/set/set.nonmember/compare.three_way.pass.cpp

## Purpose
Tests C++20 non-member three-way comparison for `std::set` and its lexicographical comparison category behavior.

## Important APIs/Data Structures
- Source size: 28 lines.
- Exercised API surface: `operator<=>`
- `std::set` with iterator, comparator, allocator, node-handle, and observer types as required by the specific test
- Local declarations/concepts: `Allocator`, `Compare`, `Key`

## Control Flow
The test builds ordered sets from arrays or initializer lists, applies the target operation, and checks iterator positions, counts, sizes, ordering, allocator/comparator state, and duplicate behavior.
Observed helpers/entry points: `main`. Assertion profile: 1 runtime assertion/check calls and 0 `static_assert` checks.

## Dependencies
- Standard/library headers: <cassert>, <set>
- Local libc++ test helpers: test_container_comparisons.h
- Lit/test-suite directives: UNSUPPORTED: c++03, c++11, c++14, c++17

## Integration Points
Feeds libc++ associative-container conformance for `<set>`; neighboring tests share allocator, iterator, comparison, and value-type utilities to cover the same tree implementation from different public APIs.

## Risks
- Tree ordering regressions may pass size checks but fail iterator position, bound lookup, comparator, or lexicographical comparison assertions.
- Allocator and comparator state are observable in many tests, so propagation or storage mistakes can regress only custom-helper instantiations.

## Test/Build Signals
- Expected signal is a `.pass.cpp` test that compiles, runs, and exits with all assertions satisfied.
- Lit directives constrain execution: UNSUPPORTED: c++03, c++11, c++14, c++17
- Compile-time assertions can fail before runtime execution.
