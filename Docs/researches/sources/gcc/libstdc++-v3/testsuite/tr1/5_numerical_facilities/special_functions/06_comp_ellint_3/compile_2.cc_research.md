# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/06_comp_ellint_3/compile_2.cc

## Purpose
This compile-only test validates the global-name TR1 declarations for `comp_ellint_3` through `<tr1/math.h>`.

## Important APIs/Data Structures
- `comp_ellint_3`
- `comp_ellint_3f`
- `comp_ellint_3l`
- Local inputs cover the `k` and `nu` parameters for each floating-point type.

## Control Flow
- `test01` initializes representative values and invokes all exposed spellings.
- There are no runtime checks or side effects.

## Dependencies
- `<tr1/math.h>`

## Integration Points
- Confirms the C-header view of the TR1 third elliptic integral stays available alongside the C++ header.

## Risks
- Compile-only coverage cannot expose calculation, exception, or ABI problems.
- The test is limited to homogeneous argument types.

## Test/Build Signals
- `// { dg-do compile }` makes this a pure declaration/overload smoke test.
