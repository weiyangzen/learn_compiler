# Research: sources/llvm-project/flang-rt/lib/runtime/complex-reduction.c

## Purpose
Provides C ABI adapter wrappers for complex-valued reductions whose implementations are written in C++. The file converts struct-returned C++ complex results into C `_Complex` values for `SUM`, `PRODUCT`, `DOT_PRODUCT`, and `REDUCE`.

## Important APIs/data structures
Defines fallback constructors/macros `CMPLXF`, `CMPLX`, `CMPLXL`, and `CMPLXF128`, C++ result-layout structs `CppComplexFloat`, `CppComplexDouble`, `CppComplexLongDouble`, and optional `CppComplexFloat128`, and the `ADAPT_REDUCTION` macro. Generated wrappers include `SumComplex*`, `ProductComplex*`, `DotProductComplex*`, and `ReduceComplex*Ref/Value` variants for supported kinds.

## Control flow
Each adapted wrapper declares the matching `Cpp...` runtime function, calls it with an out-parameter struct result, then returns a C complex value built from the struct's real and imaginary fields. Depending on preprocessor feature tests, construction uses native builtins or union-based layout conversion.

## Dependencies
Includes `complex-reduction.h` and `<float.h>`. Feature selection is controlled by macros from the header and compiler support for C complex and float128 types.

## Integration points
Used by generated Fortran calls to C complex reduction entry points declared in `complex-reduction.h`. It bridges public C ABI symbols to C++ implementations such as `CppSumComplex4` and `CppDotProductComplex8`.

## Risks
The main risk is ABI mismatch: complex return and argument layout must match compiler-generated calls, C declarations, and C++ struct layouts. Float128 availability and long-double format differences can change which variants are valid. Kind 2 and 3 complex reductions are declared in the header but noted as TODO in this adapter file.

## Test/build signals
Build tests should compile this file under C and C++-adjacent runtime configurations, with and without float128 support. Runtime tests should validate complex reductions for all available real kinds and check real/imaginary result components. No local build or test was run for this research note.
