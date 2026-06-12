# Research: sources/gcc/libstdc++-v3/testsuite/util/specfun_testcase.h

## Purpose
Collects POD testcase record types for libstdc++ special-function tests, standardizing the shape of expected inputs and outputs for many mathematical functions.

## Important APIs/Data Structures
- Defines numerous `testcase_*<_Tp>` structs, including cases for Laguerre, Legendre, beta, elliptic integrals, Bessel functions, zeta functions, Airy functions, gamma variants, dilogarithm, and Carlson symmetric forms.
- Each struct contains fields for baseline/reference values (`f0`), function parameters, and expected result `f`.

## Control Flow
- There is no executable control flow; this file is a schema header.
- Test code elsewhere can declare arrays of these PODs and iterate them uniformly.

## Dependencies
- None beyond standard language support.

## Integration Points
- Used by special-function tests to encode golden data in a typed, compile-time-friendly form.
- Templating on `_Tp` allows the same testcase schema to support `float`, `double`, `long double`, and potentially extended floating types.

## Risks
- The header provides only structure, not semantics; consistency of field meaning depends on external tests and naming conventions.
- There is a typo in the comment ("expexted"), but it has no functional effect.
- Because these are POD-like structs without constructors, callers must initialize every field explicitly.

## Test/Build Signals
- Build signal is simply successful compilation of special-function testcase arrays.
- Runtime validation occurs in external tests that compare library outputs against the `f` field and possibly `f0`.
