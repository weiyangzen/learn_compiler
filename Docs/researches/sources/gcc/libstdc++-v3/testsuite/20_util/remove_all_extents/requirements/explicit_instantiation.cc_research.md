# Research: sources/gcc/libstdc++-v3/testsuite/20_util/remove_all_extents/requirements/explicit_instantiation.cc

## Purpose
Provides compile { target c++11  coverage for std::remove_all_extents in the `explicit_instantiation` test case.
This is a compile-time semantic coverage; The file is compile-only and expresses the contract through type formation, `static_assert`, or overload-resolution checks.

## Important APIs/Data Structures
- Primary library surface: `std::remove_all_extents`.
- Public headers under test: `<type_traits>`.

## Control Flow
- There is no runtime path; successful parsing and instantiation is itself the pass condition.

## Dependencies
- Standard library dependencies: `<type_traits>`.

## Integration Points
- The file is part of the type-traits/metaprogramming coverage layer, helping keep compile-time utilities stable across language modes.

## Risks
- Trait tests are vulnerable to accidental header dependency changes because several files intentionally include only the primary standard header.

## Test/Build Signals
- Harness mode: `compile { target c++11 `.
- Language mode signal: `c++11`.
