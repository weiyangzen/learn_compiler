# Research: sources/gcc/libstdc++-v3/testsuite/29_atomics/atomic_integral/nonmembers_fetch_minmax.cc

## Purpose
This testcase targets integral atomic specializations, especially constructor forms, operator support, or non-member overloads. It is compile-only, so the expected signal is successful parsing, instantiation, overload resolution, or diagnostic emission rather than observed runtime values. One of the explicit compile-time checks is `std::is_same<decltype(r1), int>::value, ""`.

## Important APIs/Data Structures
Headers under test: `<atomic>`. Key library types/specializations: `std::atomic<int>`, `std::atomic<long>`. Notable APIs exercised: `atomic_fetch_min`, `atomic_fetch_max`.

## Control Flow
Control flow is mostly at namespace scope through declarations, macros, and compile-time assertions. Compile-time gating is significant because `static_assert` enforces `std::is_same<decltype(r1), int>::value, ""` and `std::is_same<decltype(r2), long>::value, ""`.

## Dependencies
Included headers: `<atomic>`. DejaGNU directives: `dg-do compile { target c++26 }`, `dg-require-atomic-builtins ""`.

## Integration Points
The testcase plugs into libstdc++ atomics conformance coverage and relies on target capability filters to avoid running on unsupported atomic backends. Target-specific `dg-require-*` filters make the outcome meaningful only on configurations advertising the necessary primitive support.

## Risks
Compile-only coverage can miss runtime regressions that preserve signatures and type traits but change behavior.

## Test/Build Signals
Directive summary: `dg-do compile { target c++26 }`, `dg-require-atomic-builtins ""`. Compile-time signal: 8 `static_assert` checks appear in the file. Build signal: success is determined without a standalone runtime entry point.
