# Research: sources/llvm-project/flang/lib/Optimizer/Builder/Runtime/Reduction.cpp

## Purpose

`Reduction.cpp` emits runtime calls for Fortran reduction and location intrinsics. It covers logical reductions, count, findloc, maxloc/minloc, maxval/minval, norm2, parity, product, dot_product, sum, bit reductions, and the generic `REDUCE` intrinsic with and without `DIM`.

## Important APIs and Data Structures

- Public builders include descriptor-result routines such as `genAllDescriptor`, `genAnyDescriptor`, `genParityDescriptor`, `genCountDim`, `genFindloc`, `genFindlocDim`, `genMaxloc`, `genMaxlocDim`, `genMaxvalDim`, `genMinloc`, `genMinlocDim`, `genProductDim`, `genSumDim`, `genIAllDim`, `genIAnyDim`, `genIParityDim`, and `genReduceDim`.
- Scalar-result routines include `genAll`, `genAny`, `genCount`, `genMaxval`, `genMinval`, `genNorm2`, `genParity`, `genProduct`, `genDotProduct`, `genSum`, and scalar `genReduce`.
- The file defines many `Forced*` runtime type models for real*10, real*16, integer*16, unsigned*16, complex*10, complex*16, and `REDUCE` by-reference/by-value signatures.
- Macro families such as `REAL_INTRINSIC_INSTANCES`, `INTEGER_INTRINSIC_INSTANCES`, `UNSIGNED_INTRINSIC_INSTANCES`, `COMPLEX_INTRINSIC_INSTANCES`, and `LOGICAL_INTRINSIC_INSTANCES` select a runtime function from element category and kind.

## Control Flow

Generic helpers build common runtime argument lists. `genSpecial2Args` handles specialized rank-one logical/count forms, while `genReduction2Args` through `genReduction5Args` cover descriptor-result calls with source-file and source-line diagnostics.

Specific intrinsic builders unwrap the descriptor or box element type, derive Fortran category/kind via `mlirTypeToCategoryKind`, select a runtime function with macro-expanded type dispatch, and emit a call. Complex `SUM`, `PRODUCT`, and `DOT_PRODUCT` store through a caller-provided result box and return that box; non-complex versions return the scalar call result. Character max/min and location operations use dedicated character runtime functions. `REDUCE` has separate paths for scalar-return intrinsic/logical/numeric types and result-box character/complex/derived types, and it obtains the user operation address with `fir::BoxAddrOp`.

## Dependencies

The file depends on `Reduction.h`, box and character builder helpers, `FIRBuilder.h`, `RTBuilder.h`, optimizer support utilities, runtime declarations from `flang/Runtime/reduce.h` and `flang/Runtime/reduction.h`, and MLIR func operations.

## Integration Points

Intrinsic lowering routes array reductions here when runtime support is needed, especially for descriptor-based arrays, masks, `DIM`, character results, complex results, derived types, and generic `REDUCE`. Runtime diagnostics receive source filename and line values. The file must remain synchronized with runtime reduction symbol families and kind mappings.

## Risks

The heavy macro dispatch is compact but fragile: a new kind/category requires both runtime support and correct forced type-model coverage. Source-line argument indices vary by signature and are easy to misalign. Complex and character paths use result boxes rather than scalar return values, so callers must allocate compatible storage. `REDUCE` by-reference versus by-value dispatch must match the user operation ABI. Incorrect descriptor element unwrapping can choose the wrong runtime function.

## Test and Build Signals

Build signals include successful expansion of all forced signatures and no missing runtime declarations for optional extended kinds. Test signals include FIR call checks for every reduction family across integer, unsigned, real, complex, logical, and character arrays; execution tests for masked and unmasked reductions, `DIM` variants, `BACK` and `KIND` location intrinsics, complex dot products, 128-bit/extended precision where supported, and generic `REDUCE` with by-reference and by-value operations.
