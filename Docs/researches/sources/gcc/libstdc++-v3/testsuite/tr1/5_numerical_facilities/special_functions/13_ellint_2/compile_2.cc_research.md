# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/13_ellint_2/compile_2.cc

## Purpose
This is the compile-only validation for the C-style `<tr1/math.h>` exposure of `ellint_2`. It checks that the global TR1 names still exist and are callable.

## Important APIs/Data Structures
The file calls `ellint_2`, `ellint_2f`, and `ellint_2l` directly. Only one set of local scalar inputs is used.

## Control Flow
`test01` initializes the values and performs the calls; successful compilation is the only required outcome. There is no `main`.

## Dependencies
It depends solely on `<tr1/math.h>`. That header must export the unqualified TR1 names for the second-kind elliptic integral.

## Integration Points
This complements the namespace-qualified compile check and preserves the alternate TR1 include surface for legacy consumers. It is part of the public-interface coverage, not the numerical coverage.

## Risks
The file cannot detect semantic or ABI regressions, and it does not test larger application contexts where global-name conflicts might appear. Its scope is intentionally narrow.

## Test/Build Signals
DejaGnu uses `dg-do compile`. Passing means `<tr1/math.h>` still exposes the expected `ellint_2` APIs.
