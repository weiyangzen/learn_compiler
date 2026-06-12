# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/03_beta/check_nan.cc

_Specification anchor in source: 5.2.1.3 beta_

## Purpose
This file is a runtime NaN-propagation test for `beta`. It checks both asymmetric NaN cases: NaN in the first argument with a finite second argument, and NaN in the second argument with a finite first argument.

## Important APIs/Data Structures
- Overloads exercised: `std::tr1::beta`, `std::tr1::betaf`, and `std::tr1::betal`.
- `std::numeric_limits<T>::quiet_NaN()` supplies the domain-stressing input values.
- `std::tr1::isnan` and `VERIFY` turn the expected NaN results into runtime assertions.

## Control Flow
- The test function builds `float`, `double`, and `long double` NaN values.
- It calls the `beta` overload set and stores each result in a same-precision variable.
- Each result is then validated with `std::tr1::isnan`, and `main` runs the test function(s). Beta has two helper functions so both argument positions are checked.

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
