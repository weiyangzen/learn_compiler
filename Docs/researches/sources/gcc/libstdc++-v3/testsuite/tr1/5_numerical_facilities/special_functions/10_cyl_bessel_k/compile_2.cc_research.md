# Research: sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/10_cyl_bessel_k/compile_2.cc

## Purpose
This is the C-style header companion to `compile.cc` for cylindrical modified Bessel K. It checks that `<tr1/math.h>` exports the unqualified TR1 function names.

## Important APIs/Data Structures
The file calls `cyl_bessel_k`, `cyl_bessel_kf`, and `cyl_bessel_kl` directly. Its only data is the local set of representative scalar inputs.

## Control Flow
`test01` creates one float/double/long-double argument set and performs the calls. The test ends at compile success; there is no `main`.

## Dependencies
It depends exclusively on `<tr1/math.h>`. The expected names are the global C-style TR1 entry points.

## Integration Points
This keeps the alternate TR1 include path honest for code that does not use `std::tr1::` qualification. It mirrors the interface-availability role of the C++ wrapper compile test.

## Risks
The file cannot catch runtime or ABI issues, and it does not verify that the global names are wired to the same semantics as the namespace-qualified ones. Header interaction problems beyond this isolated translation unit also remain out of scope.

## Test/Build Signals
The DejaGnu directive is `dg-do compile`. A passing build confirms `<tr1/math.h>` still provides the Bessel-K APIs.
