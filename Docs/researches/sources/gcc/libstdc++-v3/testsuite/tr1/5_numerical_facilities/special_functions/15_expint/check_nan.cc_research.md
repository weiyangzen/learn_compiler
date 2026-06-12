# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/15_expint/check_nan.cc

## Purpose
This runtime test verifies NaN propagation for the TR1 exponential integral API family. It checks that passing quiet NaN inputs through `expint` preserves NaN results across `float`, `double`, and `long double` entry points.

## Important APIs/data structures
- `std::tr1::expint`, `std::tr1::expintf`, `std::tr1::expintl`: the functions under test.
- `std::numeric_limits<T>::quiet_NaN()`: source of the NaN payloads.
- `std::tr1::isnan<T>`: result classification helper.
- `VERIFY(...)`: assertion macro from the testsuite harness.

## Control flow
`test01()` constructs NaN values in three precisions, evaluates all visible overloads, then verifies every result is NaN. `main()` calls `test01()` and returns success if no assertion fires.

## Dependencies
- `<tr1/cmath>` for the special functions and TR1 classification helpers.
- `<testsuite_hooks.h>` for `VERIFY`.
- DejaGnu directives:
  - `dg-require-c-std ""`
  - `dg-add-options ieee`
  These signal dependence on IEEE-style floating-point behavior.

## Integration points
The file is part of the TR1 special-function conformance suite and specifically guards exceptional-value handling. It validates public API semantics that callers may rely on for domain/error propagation behavior.

## Risks
- Only quiet NaN is tested; signaling NaNs, infinities, and signed zeros are not covered.
- The file assumes IEEE semantics are available, which may limit portability to unusual targets.
- It checks classification only, not preservation of payload bits or floating-point status flags.

## Test/build signals
- The IEEE-specific dg options indicate the expected behavior is target-sensitive.
- The use of all overload variants shows this file doubles as a runtime sanity check for overload dispatch as well as NaN semantics.
