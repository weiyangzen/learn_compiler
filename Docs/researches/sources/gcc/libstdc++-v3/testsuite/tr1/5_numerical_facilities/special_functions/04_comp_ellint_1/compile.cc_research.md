# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/04_comp_ellint_1/compile.cc

## Purpose
This is a compile-only API-availability test for the TR1 complete elliptic integral of the first kind in `<tr1/cmath>`.

## Important APIs/Data Structures
- `std::tr1::comp_ellint_1`
- `std::tr1::comp_ellint_1f`
- `std::tr1::comp_ellint_1l`
- Local scalars `kf`, `kd`, and `kl` provide `float`, `double`, and `long double` call sites.

## Control Flow
- `test01` creates one scalar per floating-point type.
- It performs direct calls to the generic and type-suffixed TR1 overloads.
- There is no `main` and no runtime assertion because the test passes if the translation unit compiles.

## Dependencies
- `<tr1/cmath>` is the only include and supplies the namespace-qualified TR1 declarations.

## Integration Points
- This file verifies that libstdc++ exposes the expected TR1 names in `std::tr1`.
- It complements runtime tests by validating headers and overload sets independently of numeric correctness.

## Risks
- It does not validate return types, only that calls are accepted by overload resolution.
- It does not execute any code, so ABI or runtime defects are invisible here.
- Because the return values are ignored, warnings about unused results are not part of the test contract.

## Test/Build Signals
- `// { dg-do compile }` makes compile success the only pass condition.
- No special macro is defined here, so the test also implicitly relies on normal TR1 header exposure through `<tr1/cmath>`.
