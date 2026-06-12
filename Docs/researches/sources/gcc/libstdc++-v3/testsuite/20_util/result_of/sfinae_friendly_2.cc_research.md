# Research: sources/gcc/libstdc++-v3/testsuite/20_util/result_of/sfinae_friendly_2.cc

## Purpose
Protects the SFINAE contract of `std::result_of` so invalid call expressions quietly remove overloads instead of hard-erroring in dependent contexts.
This is a compile-time semantic coverage; The file is compile-only and expresses the contract through type formation, `static_assert`, or overload-resolution checks.

## Important APIs/Data Structures
- Primary library surface: `std::result_of`.
- Public headers under test: `<type_traits>`, `<string>`.
- Local helper types: `eat`, `not_incrementable`, `inc`, `never`, `Fail`, `Fun`.
- Test entry points/helpers: `operator()`, `try_inc()`, `foo()`, `result_of_sfinae()`.

## Control Flow
- The translation unit relies on compile-time checking inside `operator()`, `try_inc()`, `foo()`, `result_of_sfinae()` or namespace-scope assertions.
- Compile-time validation is carried by `1` `static_assert` checks or equivalent dependent type formation.

## Dependencies
- Standard library dependencies: `<type_traits>`, `<string>`.

## Integration Points
- The file is part of the type-traits/metaprogramming coverage layer, helping keep compile-time utilities stable across language modes.

## Risks
- Trait tests are vulnerable to accidental header dependency changes because several files intentionally include only the primary standard header.

## Test/Build Signals
- Harness mode: `compile { target c++11 `.
- Language mode signal: `c++11`.
- Passing is purely a compile-time signal: type formation and `static_assert` evaluation must succeed.
