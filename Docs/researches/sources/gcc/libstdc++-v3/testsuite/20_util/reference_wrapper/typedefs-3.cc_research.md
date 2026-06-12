# Research: sources/gcc/libstdc++-v3/testsuite/20_util/reference_wrapper/typedefs-3.cc

## Purpose
Provides compile { target c++11  coverage for std::reference_wrapper in the `typedefs-3` test case.
This is a compile-time semantic coverage; The file is compile-only and expresses the contract through type formation, `static_assert`, or overload-resolution checks.

## Important APIs/Data Structures
- Primary library surface: `std::reference_wrapper`.
- Public headers under test: `<functional>`, `<type_traits>`.
- Local helper types: `S`, `S0`, `S1`, `S2`, `S01`, `S02`.
- Test entry points/helpers: `test()`.

## Control Flow
- `main()` exists only to instantiate or trigger the test body.
- Compile-time validation is carried by `9` `static_assert` checks or equivalent dependent type formation.

## Dependencies
- Standard library dependencies: `<functional>`, `<type_traits>`.
- Harness directives influence the build with `"argument_type removed for C++20" { c++20`.

## Integration Points
- This case plugs into the broader `reference_wrapper` matrix that covers construction, invocation, deduction, common-reference behavior, and diagnostics.

## Risks
- The test is small, but it still depends on public-header behavior remaining stable across language modes and target-specific harness options.

## Test/Build Signals
- Harness mode: `compile { target c++11 `.
- Language mode signal: `c++11`.
- Passing is purely a compile-time signal: type formation and `static_assert` evaluation must succeed.
