# Research: sources/llvm-project/flang/include/flang/Optimizer/Builder/Runtime/Inquiry.h

## Purpose
`Runtime/Inquiry.h` declares runtime-call builders for array inquiry intrinsics. It handles bounds, shape, size, and contiguity queries when descriptor-based runtime support is needed.

## Important APIs/Data Structures
The APIs are `genLboundDim`, `genLbound`, `genUbound`, `genShape`, `genSize`, `genSizeDim`, `genIsContiguous`, and `genIsContiguousUpTo`. They operate on array descriptors, result storage or result boxes, dimension values, and kind values.

## Control Flow
Lowering selects scalar-return helpers for dimension-specific or rank-one cases and descriptor/result-storage helpers for whole-array results. `UBOUND` with a `DIM` argument is documented as lowered through `SIZE() + LBOUND() - 1` rather than a direct runtime call.

## Dependencies
The header forward declares MLIR value/location and `fir::FirOpBuilder`. It depends on FIR descriptor conventions for arrays.

## Integration Points
This API is used by intrinsic lowering for `LBOUND`, `UBOUND`, `SHAPE`, `SIZE`, and `IS_CONTIGUOUS`. It complements HLFIR/FIR shape helpers that can answer simple inquiries without runtime calls.

## Risks
Dimension indexing, result kind, and descriptor rank must match runtime expectations. Some inquiries can be folded or generated inline; choosing runtime calls unnecessarily can affect optimization, while avoiding them incorrectly can lose descriptor-only information.

## Test/Build Signals
Tests should cover scalar DIM and whole-array inquiry forms, assumed-rank/descriptor-backed arrays, result kind arguments, and contiguity checks. FileCheck can verify when runtime calls are emitted versus inline expressions.
