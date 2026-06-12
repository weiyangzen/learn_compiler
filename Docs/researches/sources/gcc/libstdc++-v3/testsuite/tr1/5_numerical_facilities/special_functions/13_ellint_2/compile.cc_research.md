# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/13_ellint_2/compile.cc

## Purpose
This compile-only test ensures `<tr1/cmath>` exposes the namespace-qualified TR1 APIs for the incomplete elliptic integral of the second kind. It is about interface availability.

## Important APIs/Data Structures
The exercised APIs are `std::tr1::ellint_2`, `std::tr1::ellint_2f`, and `std::tr1::ellint_2l`. Local scalars provide representative `k` and `phi` inputs across the three floating-point widths.

## Control Flow
`test01` builds the sample arguments and performs the five calls needed to cover the overload family. There is no runtime assertion path.

## Dependencies
The file includes only `<tr1/cmath>`. It relies on the public TR1 header to provide the declarations in `std::tr1`.

## Integration Points
This is the header smoke test that pairs with the runtime `ellint_2` checks. It catches interface regressions early and cheaply.

## Risks
Compile-only coverage cannot reveal runtime numeric defects or linkage issues. The chosen call sites are minimal and do not explore harder overload-resolution contexts.

## Test/Build Signals
The DejaGnu directive is `dg-do compile`. A successful build means the namespace-qualified TR1 second-kind elliptic integral APIs are present.
