# Research: sources/llvm-project/flang/include/flang/Runtime/matmul.h

## Purpose
Declares runtime APIs for the Fortran `MATMUL` transformational intrinsic, including generic descriptor-driven and specialized type-pair entry points.

## Important APIs/Data Structures
- General allocating API: `Matmul`.
- Direct non-allocating API: `MatmulDirect`.
- Macro-generated specialized APIs named `Matmul<XCAT><XKIND><YCAT><YKIND>` and `MatmulDirect...`.
- `Descriptor` carries operand shape, kind, type category, and result storage.

## Control Flow
Lowering calls the generic API when type/shape information is fully descriptor-driven or a specialized API when operand categories are known. Allocating forms allocate/establish result descriptors; direct forms write into pre-established result storage.

## Dependencies
Includes float128/uint128 support, `entry-names.h`, and `matmul-instances.inc`.

## Integration Points
Used by lowering for `MATMUL` over numeric and logical arrays. The specialized declarations integrate with the macro instance table to cover common kind/category combinations and optional extended kinds.

## Risks
Conformance of matrix/vector ranks and extents must be checked by runtime or lowering. Direct calls can corrupt memory if result storage is wrong. Type-pair feature gates must match runtime definitions to avoid unresolved symbols.

## Test/Build Signals
Tests should cover vector-vector, matrix-vector, vector-matrix, matrix-matrix, logical MATMUL, mixed numeric categories, direct result calls, and extended kinds where supported. Build signals include specialized symbol generation for all configured type pairs.
