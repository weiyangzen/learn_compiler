# Research: sources/llvm-project/flang-rt/lib/runtime/matmul-transpose.h

## Purpose
`matmul-transpose.h` implements a fused `MATMUL(TRANSPOSE(x), y)` runtime operation. It avoids materializing the transpose by swapping left-hand-side indices inside the multiplication kernels.

## Important APIs/Data Structures
- `MatrixTransposedTimesMatrix` and `MatrixTransposedTimesVector`: contiguous numeric kernels for transposed left operand.
- `DoMatmulTranspose(...)`: validates ranks/shapes, establishes or checks result descriptors, and selects fast or general paths.
- `MatmulTransposeHelper<XCAT, XKIND, YCAT, YKIND>`: descriptor type validator and dispatcher.
- `MATMUL_INSTANCE` and `MATMUL_DIRECT_INSTANCE`: generate `MatmulTranspose...` and `MatmulTransposeDirect...` exports.

## Control Flow
`DoMatmulTranspose` computes result extent from `x` dimension 1 and optional `y` dimension 1, allocates or checks the result descriptor, and verifies that `x` dimension 0 matches `y` dimension 0. Numeric contiguous cases use fused kernels that read `x(k,i)` and `y(k,j)`. General fallbacks use descriptor element access. A vector-times-matrix form is rejected because `TRANSPOSE` is defined only for rank-2 matrices.

## Dependencies
The header depends on descriptors, terminators, runtime tools, optional values, C++ type mappings, and entry-name macros. It uses the same result-type machinery as `matmul.h`.

## Integration Points
`matmul-transpose-*.cpp` files instantiate this header for concrete category/kind pairs. It is an optimization-oriented runtime entry for compiler lowering patterns that can recognize `MATMUL(TRANSPOSE(...), ...)`.

## Risks
The fused indexing differs from ordinary MATMUL and is easy to regress for noncontiguous descriptors or lower bounds. The fast paths require correct detection of column strides. The file comments note that its value should be revisited if ordinary MATMUL is later replaced with BLAS routines.

## Test/Build Signals
Tests should compare fused results against explicit `MATMUL(TRANSPOSE(x), y)` for matrix-matrix and matrix-vector cases, including noncontiguous sections, lower bounds, logical operands, and invalid vector transpose shapes. Builds should cover all target-dependent instantiation files.
