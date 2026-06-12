# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/05_comp_ellint_2/compile_2.cc

## Purpose
This is the `<tr1/math.h>` compile-only test for the complete elliptic integral of the second kind, validating global-name exposure.

## Important APIs/Data Structures
- `comp_ellint_2`
- `comp_ellint_2f`
- `comp_ellint_2l`
- The file uses three local floating-point variables to trigger overload resolution.

## Control Flow
- `test01` initializes the three input variables and calls each function spelling.
- No result is consumed and no runtime entry point exists.

## Dependencies
- `<tr1/math.h>`

## Integration Points
- Verifies the legacy TR1 C-header path in addition to the namespace-qualified C++ header path.

## Risks
- Compile-only coverage leaves runtime and numerical issues untouched.
- The test does not distinguish between subtle ABI mismatches and fully correct declarations if both still compile.

## Test/Build Signals
- `// { dg-do compile }` means the translation unit either compiles or fails the test.
