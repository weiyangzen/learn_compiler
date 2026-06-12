# Research: sources/llvm-project/flang-rt/lib/runtime/matmul.h

## Purpose
`matmul.h` contains the shared template implementation for Fortran `MATMUL`. It handles allocating and direct-result entry points, numeric and logical operands, rank combinations, contiguous fast paths, and general descriptor-based fallbacks.

## Important APIs/Data Structures
- `Accumulator<RCAT, RKIND, XT, YT>`: generic descriptor accumulator for noncontiguous and logical cases.
- `MatrixTimesMatrix`, `MatrixTimesVector`, `VectorTimesMatrix` and helper wrappers: contiguous numeric kernels with optional column byte strides.
- `DoMatmul(...)`: validates ranks/shapes, establishes or checks the result descriptor, and executes the chosen algorithm.
- `MatmulHelper<XCAT, XKIND, YCAT, YKIND>`: validates descriptor runtime type against the instantiated type.
- `MATMUL_INSTANCE` and `MATMUL_DIRECT_INSTANCE`: generate exported allocating and direct-result runtime entry points.

## Control Flow
`DoMatmul` derives result rank from operand ranks and crashes on invalid rank products. It establishes an allocatable result when requested or checks an existing result descriptor for direct mode. It verifies the contracted dimension, computes result type through `GetResultType`, then prefers contiguous numeric kernels when both inputs are contiguous in their first dimension and the result is contiguous or newly allocated. Otherwise it falls back to descriptor subscripting loops. Logical MATMUL uses OR of pairwise AND rather than arithmetic multiplication.

## Dependencies
The header uses descriptors, terminators, runtime memory helpers, optional values, C++ type mapping (`CppTypeFor`), entry-name macros, and `cstring`. It depends on result-type and logical-element helpers supplied by included runtime headers.

## Integration Points
The many `matmul-*.cpp` files include this header and instantiate selected operand kind/category combinations. Compiler lowering calls the generated `Matmul...` or `MatmulDirect...` symbols.

## Risks
Shape and stride calculations are correctness-critical, especially for non-unit column strides and direct-result descriptors. Contiguous paths are manual nested loops with TODO BLAS replacements, so performance may lag and future BLAS integration must preserve Fortran descriptor semantics. Integer overflow in extent products is not explicitly handled in the loops.

## Test/Build Signals
Tests should cover matrix-matrix, matrix-vector, vector-matrix, logical operands, mixed numeric kinds, noncontiguous sections, direct-result descriptors, and shape mismatch diagnostics. Build signals come from successful instantiation across all `matmul-*.cpp` variant files and target-dependent extended kinds.
