# Research: sources/gcc/libstdc++-v3/testsuite/20_util/optional/cons/deduction.cc

## Purpose
This compile-only test validates class template argument deduction for `std::optional`, especially with move-only payloads.

## Important APIs/data structures
Primary library surface: `std::optional`, `std::is_same_v`, `std::move`. Local scaffolding types: `MoveOnly`. Named helper/test functions: `main`. Assertion machinery: `static_assert`. Headers in play: `<optional>`, `<type_traits>`.

## Control flow
The runtime path is driven by `main`, which dispatches into helper tests such as none. There are 6 compile-time assertions, so most behavior is checked by type formation and constant-expression evaluation rather than by observable runtime output.

## Dependencies
The direct header dependencies are `<optional>`, `<type_traits>`.

## Integration points
These files integrate `std::optional` with scalar conversions, nested optionals, exception types, hashing, constexpr evaluation, and defect-report fixes that changed overload resolution or triviality propagation.

## Risks
`std::optional` is overloaded heavily around construction, assignment, and conversion, so regressions often appear only in ambiguous or nested cases where engagement state and payload conversion compete.

## Test/build signals
DejaGnu directives: `// { dg-do compile { target c++17 } }`. This is a compile-only testsuite case, so success is defined by template instantiation, accepted diagnostics, and sometimes warning or assembler expectations.
