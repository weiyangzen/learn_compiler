# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/14_ellint_3/compile_2.cc

## Purpose
This is the C-header variant of the `ellint_3` compile smoke test. It checks that including `<tr1/math.h>` exposes the TR1 special-function names in the unqualified namespace expected by that header form.

## Important APIs/data structures
- `ellint_3`, `ellint_3f`, `ellint_3l`: the unqualified functions under test.
- `std::atan2`: still used to construct the phase angle inputs.
- The same local scalar argument groups for `float`, `double`, and `long double`.

## Control flow
`test01()` creates representative arguments, calls the unqualified functions for each supported floating type, and returns. The file contains no `main` and no assertions, so only parsing, declaration lookup, and overload matching matter.

## Dependencies
- `<tr1/math.h>` for the legacy C-style TR1 math declarations.
- `std::atan2` from the same header path.
- The `// { dg-do compile }` harness directive.

## Integration points
The test complements the `<tr1/cmath>` version by checking the alternate public include path. Together they verify that both header families export the TR1 incomplete elliptic integral interfaces expected by downstream consumers.

## Risks
- Numerical correctness is not exercised.
- The test is sensitive only to visibility and callable signatures, not semantic behavior.
- It assumes the header should expose unqualified names; if header policy changes, this test would fail even if the implementation remains numerically sound.

## Test/build signals
- Compile-only status makes this a declaration-regression sentinel.
- The mirrored structure relative to `compile.cc` is a strong signal that header coverage, not algorithm coverage, is the intent.
