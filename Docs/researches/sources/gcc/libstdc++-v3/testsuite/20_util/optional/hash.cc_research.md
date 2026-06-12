# Research: sources/gcc/libstdc++-v3/testsuite/20_util/optional/hash.cc

## Purpose
This file validates `std::hash<std::optional<T>>`, including enablement rules, value equivalence with `std::hash<T>`, and the deprecation/removal of legacy nested typedefs across language modes. Source-side regression markers include `PR libstdc++/82262`.

## Important APIs/data structures
Primary library surface: `std::hash`, `std::optional`, `std::true_type`, `std::false_type`, `std::is_invocable_v`, `std::void_t`. Local scaffolding types: `S`, `T`. Named helper/test functions: `f`, `hashable`, `main`. Local aliases and typedef names: `result_type`, `argument_type`. Assertion machinery: `static_assert`, `VERIFY`. Headers in play: `<optional>`, `<testsuite_hooks.h>`.

## Control flow
The runtime path is driven by `main`, which dispatches into helper tests such as none. There are 8 compile-time assertions, so most behavior is checked by type formation and constant-expression evaluation rather than by observable runtime output. There are 2 `VERIFY` checks, indicating the file executes the tested library API and then validates engagement state, equality, addresses, or exception outcomes.

## Dependencies
The direct header dependencies are `<optional>`, `<testsuite_hooks.h>`. `<testsuite_hooks.h>` provides the `VERIFY` macro used by runtime tests in the libstdc++ testsuite harness.

## Integration points
These files integrate `std::optional` with scalar conversions, nested optionals, exception types, hashing, constexpr evaluation, and defect-report fixes that changed overload resolution or triviality propagation. The negative and warning directives integrate the source with DejaGnu diagnostics, so the exact failure mode matters, not just whether compilation succeeds.

## Risks
`std::optional` is overloaded heavily around construction, assignment, and conversion, so regressions often appear only in ambiguous or nested cases where engagement state and payload conversion compete.

## Test/build signals
DejaGnu directives: `// { dg-do run { target c++17 } }`, `using R1 = std::hash<std::optional<int>>::result_type; // { dg-warning "deprecated" "" { target c++17_only } }`, `using A1 = std::hash<std::optional<int>>::argument_type; // { dg-warning "deprecated" "" { target c++17_only } }`, `using R2 = std::hash<std::optional<char>>::result_type; // { dg-warning "deprecated" "" { target c++17_only } }`, `using A2 = std::hash<std::optional<char>>::argument_type; // { dg-warning "deprecated" "" { target c++17_only } }`. This is a runtime testsuite case, so successful compilation alone is insufficient; the executed assertions must also hold. Expected warnings are part of the pass condition in the relevant language mode.
