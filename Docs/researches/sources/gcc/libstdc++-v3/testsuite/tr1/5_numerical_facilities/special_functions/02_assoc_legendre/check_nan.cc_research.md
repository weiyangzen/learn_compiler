# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/02_assoc_legendre/check_nan.cc

_Specification anchor in source: 5.2.1.2 assoc_legendre_

## Purpose
This file is a runtime NaN-propagation test for `assoc_legendre`. It checks that quiet NaN inputs propagate through every precision-specific entry point.

## Important APIs/Data Structures
- Overloads exercised: `std::tr1::assoc_legendre`, `std::tr1::assoc_legendref`, and `std::tr1::assoc_legendrel`.
- `std::numeric_limits<T>::quiet_NaN()` supplies the domain-stressing input values.
- `std::tr1::isnan` and `VERIFY` turn the expected NaN results into runtime assertions.

## Control Flow
- The test function builds `float`, `double`, and `long double` NaN values.
- It calls the `assoc_legendre` overload set and stores each result in a same-precision variable.
- Each result is then validated with `std::tr1::isnan`, and `main` runs the test function(s).

## Dependencies
- Depends on `<tr1/cmath>` for the special function overloads and `std::tr1::isnan`.
- Uses `testsuite_hooks.h` for `VERIFY` assertions.
- The IEEE-focused directives request an environment where NaN behavior is meaningful and stable.

## Integration Points
- Complements the compile-only and numeric-reference tests in the same special-function family.
- Acts as a regression guard for domain-handling changes inside libstdc++ TR1 wrappers and the underlying math implementation.

## Risks
- It only checks NaN propagation, not finite-value accuracy or exception flags.
- The test assumes the target configuration honors IEEE NaN semantics because of the testsuite options.

## Test/Build Signals
- Uses `dg-require-c-std ""` together with `dg-add-options ieee` to request IEEE-capable test conditions.
- The file is a runtime assertion test driven by `main` and `VERIFY`.
