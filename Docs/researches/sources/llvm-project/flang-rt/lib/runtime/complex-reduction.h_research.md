# Research: sources/llvm-project/flang-rt/lib/runtime/complex-reduction.h

## Purpose
Declares C ABI interfaces for complex reduction operations used by the flang runtime.

## Important APIs/data structures
Defines complex ABI typedefs for float, double, long double, and optional float128 complex representations. It declares `SumComplex*`, `ProductComplex*`, `DotProductComplex*`, `ReduceComplex*Ref/Value`, and `ReduceComplex*DimRef/DimValue` symbols. Function pointer typedefs model user-supplied complex `REDUCE` operations by reference or by value.

## Control flow
The header is primarily declarative and preprocessor-driven. It defines common argument-list macros for whole-array reductions, dot products, scalar `REDUCE`, and dimensional `REDUCE`, then declares the per-kind symbols gated by `HAS_FLOAT80`, `HAS_LDBL128`, and `HAS_FLOAT128`.

## Dependencies
Depends on compiler support macros for C complex, `long double`, and float128. It is paired with `complex-reduction.c` and with runtime reduction declarations from the broader flang runtime.

## Integration points
Included by `complex-reduction.c` and by call sites that need a consistent complex ABI contract. It allows Fortran reductions over complex arrays to expose stable runtime symbols even when the host compiler represents complex types differently.

## Risks
Preprocessor macros can obscure symbol declarations and make unsupported combinations fail only in specific build configurations. Complex ABI typedefs must match all callers and the C adapter implementation. Float128 and long-double portability are the highest-risk areas.

## Test/build signals
Compilation across target triples is the primary signal. Runtime tests should compare complex reductions against expected real and imaginary values for each enabled kind. No local build or test was run for this research note.
