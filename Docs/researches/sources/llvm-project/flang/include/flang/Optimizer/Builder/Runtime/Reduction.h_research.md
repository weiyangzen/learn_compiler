# Research: sources/llvm-project/flang/include/flang/Optimizer/Builder/Runtime/Reduction.h

## Purpose
`Runtime/Reduction.h` declares runtime-call builders for Fortran array reduction intrinsics. It covers logical reductions, count, dot product, locational extrema, extrema values, norm, product/sum, bitwise integer reductions, parity, and the generic `REDUCE` intrinsic.

## Important APIs/Data Structures
The API surface includes descriptor-result helpers such as `genAllDescriptor`, `genAnyDescriptor`, `genParityDescriptor`, `genCountDim`, `genFindloc`, `genFindlocDim`, `genMaxloc`, `genMaxlocDim`, `genMinloc`, `genMinlocDim`, `genMaxvalChar`, `genMaxvalDim`, `genMinvalChar`, `genMinvalDim`, `genNorm2Dim`, `genProductDim`, `genSumDim`, `genIAllDim`, `genIAnyDim`, `genIParityDim`, and `genReduceDim`. Scalar-return variants include `genAll`, `genAny`, `genCount`, `genDotProduct`, `genMaxval`, `genMinval`, `genNorm2`, `genParity`, `genProduct`, `genSum`, `genIAll`, `genIAny`, `genIParity`, and scalar `genReduce`.

## Control Flow
Intrinsic lowering chooses the runtime helper according to intrinsic name, presence of `DIM`, result type category, mask/back/kind arguments, and whether the result is scalar or descriptor-backed. Character and derived-type reductions store results in provided boxes; numeric/logical scalar reductions may return an MLIR value directly.

## Dependencies
The header includes MLIR func ops and forward declares `fir::ExtendedValue` and `fir::FirOpBuilder`. It depends on runtime reduction APIs and descriptor boxing conventions.

## Integration Points
`IntrinsicCall.h` uses these helpers through generic reduction templates for `SUM`, `PRODUCT`, `MAXVAL`, `MINVAL`, `MAXLOC`, `MINLOC`, `FINDLOC`, `COUNT`, `ALL`, `ANY`, `PARITY`, integer bit reductions, `NORM2`, `DOT_PRODUCT`, and `REDUCE`.

## Risks
The matrix of variants is large: DIM vs no DIM, scalar vs descriptor result, character vs numeric, optional mask, kind, back, operation callback ABI, identity, ordered flag, and by-reference callback mode must align. Generic `REDUCE` is especially ABI-sensitive because operation callback type differs by element category.

## Test/Build Signals
Tests should cover each reduction family with and without DIM, masks, kind arguments, back arguments, rank-one scalar returns, character results, complex/derived reductions, and user operation callbacks for `REDUCE`. Runtime tests should validate result values and descriptor shapes.
