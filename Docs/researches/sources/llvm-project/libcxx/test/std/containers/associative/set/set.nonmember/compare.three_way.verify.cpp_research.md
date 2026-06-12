# Research: sources/llvm-project/libcxx/test/std/containers/associative/set/set.nonmember/compare.three_way.verify.cpp

## Purpose
Negative compile verification for `std::set` three-way comparison constraints with non-three-way-comparable element types.

## Important APIs/Data Structures
- Source size: 61 lines.
- Exercised API surface: `operator<=>`
- `std::set` with iterator, comparator, allocator, node-handle, and observer types as required by the specific test
- `test_allocator` helper for allocator identity/propagation probes
- Local declarations/concepts: `Allocator`, `Compare`, `Key`

## Control Flow
The file is primarily compile-time control flow: declarations, concepts, `static_assert`s, or expected diagnostics are checked by the libc++ test runner without meaningful runtime sequencing.
Observed helpers/entry points: `main`. Assertion profile: 0 runtime assertion/check calls and 0 `static_assert` checks.

## Dependencies
- Standard/library headers: <set>
- Local libc++ test helpers: test_allocator.h
- Lit/test-suite directives: UNSUPPORTED: c++03, c++11, c++14, c++17

## Integration Points
Feeds libc++ associative-container conformance for `<set>`; neighboring tests share allocator, iterator, comparison, and value-type utilities to cover the same tree implementation from different public APIs.

## Risks
- Tree ordering regressions may pass size checks but fail iterator position, bound lookup, comparator, or lexicographical comparison assertions.
- Allocator and comparator state are observable in many tests, so propagation or storage mistakes can regress only custom-helper instantiations.

## Test/Build Signals
- Expected build signal is verifier-matched diagnostics from the annotated negative test.
- Lit directives constrain execution: UNSUPPORTED: c++03, c++11, c++14, c++17
