# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/16_hermite/check_nan.cc

## Purpose
This runtime test verifies NaN propagation for the TR1 Hermite polynomial API. It checks that a finite polynomial order combined with NaN abscissas yields NaN results across all exposed floating overloads.

## Important APIs/data structures
- `std::tr1::hermite`, `std::tr1::hermitef`, `std::tr1::hermitel`.
- `std::numeric_limits<T>::quiet_NaN()`.
- `std::tr1::isnan<T>`.
- `VERIFY(...)`.
- The polynomial degree `unsigned int n = 5`, which is the discrete parameter passed to every call.

## Control flow
`test01()` constructs NaN values in three precisions, fixes the polynomial order at `5`, computes Hermite values through each overload, and verifies that every result is NaN. `main()` invokes that single test function.

## Dependencies
- `<tr1/cmath>` for the Hermite APIs and classification helpers.
- `<testsuite_hooks.h>` for assertions.
- DejaGnu IEEE-related directives:
  - `dg-require-c-std ""`
  - `dg-add-options ieee`

## Integration points
The file contributes exceptional-value coverage for the TR1 Hermite public API inside the libstdc++ testsuite. It tests argument classification behavior without depending on the details of the Hermite recurrence itself.

## Risks
- Only NaN in the `x` parameter is covered; invalid or large `n` behavior is not explored.
- The result classification is tested, but not floating-point exception flags or NaN payload retention.
- Because `n` is small and fixed, interactions between high order and exceptional inputs are not constrained.

## Test/build signals
- IEEE harness options indicate the expected semantics rely on standard NaN behavior.
- Separate suffixed and generic overload calls show this file also acts as a runtime check that each overload routes consistently.
