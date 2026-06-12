# Research: sources/gcc/libstdc++-v3/testsuite/20_util/optional/cons/value_neg.cc

## Purpose
This negative compile test checks that implicit conversions into `std::optional<T>` remain rejected when the wrapped type constructor is explicit or otherwise unavailable.

## Important APIs/data structures
Primary library surface: `std::optional`, `std::unique_ptr`, `std::in_place_t`, `std::in_place`. Local scaffolding types: `X`, `U`. Named helper/test functions: `main`. Headers in play: `<optional>`, `<string>`, `<memory>`.

## Control flow
The runtime path is driven by `main`, which dispatches into helper tests such as none.

## Dependencies
The direct header dependencies are `<optional>`, `<string>`, `<memory>`.

## Integration points
These files integrate `std::optional` with scalar conversions, nested optionals, exception types, hashing, constexpr evaluation, and defect-report fixes that changed overload resolution or triviality propagation. The negative and warning directives integrate the source with DejaGnu diagnostics, so the exact failure mode matters, not just whether compilation succeeds.

## Risks
`std::optional` is overloaded heavily around construction, assignment, and conversion, so regressions often appear only in ambiguous or nested cases where engagement state and payload conversion compete. Negative tests also risk becoming over-permissive: if SFINAE or constraints loosen unintentionally, these files will start compiling and expose missing diagnostics.

## Test/build signals
DejaGnu directives: `// { dg-do compile { target c++17 } }`, `std::optional<X> ox2 = 42; // { dg-error "conversion" }`, `std::optional<std::unique_ptr<int>> oup2 = new int; // { dg-error "conversion" }`, `std::optional<U> ou(std::in_place); // { dg-error "no matching" }`, `// { dg-prune-output "no type .*enable_if" }`, `// { dg-prune-output "no matching function for call to 'main..::U::U..'" }`. This is a compile-only testsuite case, so success is defined by template instantiation, accepted diagnostics, and sometimes warning or assembler expectations. Expected hard errors are part of the pass condition.
