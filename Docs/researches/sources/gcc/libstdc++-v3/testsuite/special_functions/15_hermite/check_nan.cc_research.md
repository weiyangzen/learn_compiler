# Research: sources/gcc/libstdc++-v3/testsuite/special_functions/15_hermite/check_nan.cc

## Purpose
This runtime test checks that Hermite polynomial evaluation propagates NaN inputs correctly across all public overloads for a representative order `n = 5`.

## Important APIs/Data Structures
- `std::hermite`, `std::hermitef`, `std::hermitel`
- `std::numeric_limits<T>::quiet_NaN()`
- `std::isnan`
- Local order parameter `unsigned int n = 5`
- `VERIFY`

## Control Flow
`test01()` constructs NaN inputs of each floating type, evaluates the generic and type-specific Hermite APIs, and verifies every result is NaN. `main()` calls `test01()`.

## Dependencies
- `<cmath>`
- `<testsuite_hooks.h>`
- `dg-do run { target c++11 }`
- `dg-require-c-std ""`, `dg-add-options ieee`
- `-D__STDCPP_WANT_MATH_SPEC_FUNCS__`

## Integration Points
This file is the NaN-domain contract for the `15_hermite` test directory. It sits alongside compile visibility checks and a large accuracy table.

## Risks
- Only one polynomial order is sampled.
- The test does not explore behavior for invalid order values, infinities, or large finite magnitudes.

## Test/Build Signals
- Expected action: run successfully with all five NaN checks passing.
- Failure indicates a user-visible domain-handling bug for at least one overload.
