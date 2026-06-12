# Research: sources/llvm-project/libcxx/test/std/containers/associative/set/set.cons/move_assign.pass.cpp

## Purpose
Tests `std::set` move assignment across allocator propagation and comparator configurations.

## Important APIs/Data Structures
- Source size: 98 lines.
- Exercised API surface: `get_allocator`, `key_comp`, `empty`, `move`
- `std::set` with iterator, comparator, allocator, node-handle, and observer types as required by the specific test
- `min_allocator` helper for minimal allocator coverage
- `test_allocator` helper for allocator identity/propagation probes
- `MoveOnly` helper for move-only element coverage
- Local declarations/concepts: `A`

## Control Flow
The test builds ordered sets from arrays or initializer lists, applies the target operation, and checks iterator positions, counts, sizes, ordering, allocator/comparator state, and duplicate behavior.
Observed helpers/entry points: `main`. Assertion profile: 15 runtime assertion/check calls and 0 `static_assert` checks.

## Dependencies
- Standard/library headers: <set>, <cassert>
- Local libc++ test helpers: test_macros.h, MoveOnly.h, ../../../test_compare.h, test_allocator.h, min_allocator.h
- Lit/test-suite directives: UNSUPPORTED: c++03

## Integration Points
Feeds libc++ associative-container conformance for `<set>`; neighboring tests share allocator, iterator, comparison, and value-type utilities to cover the same tree implementation from different public APIs.

## Risks
- Tree ordering regressions may pass size checks but fail iterator position, bound lookup, comparator, or lexicographical comparison assertions.
- Allocator and comparator state are observable in many tests, so propagation or storage mistakes can regress only custom-helper instantiations.
- Move-only values, node handles, and lifetime counters expose ownership bugs that ordinary integer tests would miss.

## Test/Build Signals
- Expected signal is a `.pass.cpp` test that compiles, runs, and exits with all assertions satisfied.
- Lit directives constrain execution: UNSUPPORTED: c++03
