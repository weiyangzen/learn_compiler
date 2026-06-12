# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/12_ellint_1/compile_2.cc

## Purpose
This is the `<tr1/math.h>` compile-only companion for `ellint_1`. It checks that the unqualified TR1 names remain available through the C-style header.

## Important APIs/Data Structures
The file calls `ellint_1`, `ellint_1f`, and `ellint_1l` directly. It uses one set of local floating-point `k` and `phi` variables.

## Control Flow
`test01` initializes the sample inputs and performs the calls. There is no runtime control flow beyond compilation itself.

## Dependencies
The file depends exclusively on `<tr1/math.h>`. That header must export the global TR1 elliptic-integral names.

## Integration Points
This complements `compile.cc` by covering the alternate include path used by legacy TR1-style code. It helps ensure both public header surfaces remain consistent.

## Risks
This check cannot validate semantics or ABI behavior. It also does not explore multi-header interactions or namespace-collision scenarios that may matter in larger builds.

## Test/Build Signals
DejaGnu marks the file `dg-do compile`. A successful build confirms the C-style TR1 first-kind elliptic integral names are exposed.
