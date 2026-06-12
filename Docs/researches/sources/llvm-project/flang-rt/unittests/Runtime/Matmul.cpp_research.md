# Research: sources/llvm-project/flang-rt/unittests/Runtime/Matmul.cpp

## Purpose
This file tests the Flang runtime `MATMUL` intrinsic for integer and logical operands, including matrix-matrix, vector-matrix, matrix-vector, direct-result, and non-contiguous section cases.

## Important APIs/data structures
Inputs are built with `MakeArray` for `Integer` kinds 2, 4, 8 and `Logical` kinds 1 and 2. Results use `StaticDescriptor<2, true>` and are inspected through descriptor rank, bounds, type code, and element values. Runtime APIs include typed entries such as `RTNAME(MatmulInteger4Integer2)`, `RTNAME(MatmulDirectInteger4Integer2)`, `RTNAME(MatmulInteger8Integer4)`, `RTNAME(MatmulInteger2Integer8)`, and `RTNAME(MatmulLogical1Logical2)`.

## Control flow
The test first computes contiguous products and validates allocated result descriptors. It then zeroes and reuses a result for the direct variant, destroys results between cases, constructs CFI sections from padded source arrays, and reruns the same products through non-contiguous descriptors. It ends with logical matrix multiplication semantics.

## Dependencies
Dependencies include `flang/Runtime/matmul.h`, descriptor/type-code headers, allocation and C++ type helpers, `tools.h`, CFI section support, and gtest.

## Integration points
The file validates runtime entry points that lowering calls for `MATMUL`. It also checks descriptor allocation, result lower-bound conventions, mixed kind promotion, non-contiguous descriptor iteration, and logical `.AND.`/`.OR.` style multiplication.

## Risks
Shape compatibility, stride handling, and result kind selection are the main risk areas. Reusing a preallocated descriptor in the direct path can expose stale lower bounds or failure to overwrite data. Non-contiguous sections depend on correct CFI indexing.

## Test/build signals
Passing tests indicate the runtime can allocate and populate `MATMUL` results correctly for supported integer/logical combinations and non-contiguous views. Failures often indicate result descriptor shape/type bugs or section traversal errors.
