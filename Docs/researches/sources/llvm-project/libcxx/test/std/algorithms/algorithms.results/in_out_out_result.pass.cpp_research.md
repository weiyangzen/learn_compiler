# Research: sources/llvm-project/libcxx/test/std/algorithms/algorithms.results/in_out_out_result.pass.cpp

## Purpose
This test validates `std::ranges::in_out_out_result<I, O1, O2>` as one of the standard ranges algorithm result aggregates. It checks converting constructors, move-only behavior, member names, and structured binding support for one input member and two output members.

## Important APIs/data structures
The important data structure is `std::ranges::in_out_out_result<I, O1, O2>`. Local helper types `A`, `B`, `C`, `NotConvertible`, and a `ConvertibleFrom`/`ConstructibleFrom` wrapper model explicit-only, implicit, lvalue-reference-only, failed, and observable conversions. `MoveOnly` verifies non-copyable member propagation.

## Control flow
Top-level `static_assert`s reject explicit or impossible conversions, accept implicit conversions from equivalent result objects, check const/reference/rvalue conversion paths, and verify move construction with `MoveOnly`. The constexpr `test` function initializes a result, converts it to wrapper member types, moves a result containing `MoveOnly`, and destructures the aggregate with structured bindings to verify `in` and `out1/out2` values.

## Dependencies
Depends on `<algorithm>`, `<cassert>`, `<type_traits>`, and `MoveOnly.h`; some files also include `<utility>`. Lit disables modes before C++20 for result objects introduced later in the standard.

## Integration points
These result types are the public return contracts for many ranges algorithms. This test ensures libc++'s aggregate layout and conversion operators remain compatible with aliases such as copy, mismatch, permutation, minmax, and fold/iota result types.

## Risks
The risk is subtle over- or under-constraining of converting constructors, especially with const references and move-only members. A regression can compile many algorithms but break structured bindings or cross-result conversions at user call sites.

## Test/build signals
Pass signals are successful `static_assert`s, runtime assertions, and `static_assert(test())`.
