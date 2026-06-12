# Research: sources/llvm-project/flang/lib/Optimizer/Builder/Runtime/Inquiry.cpp

## Purpose

This file emits runtime calls for descriptor-based inquiry intrinsics: `LBOUND`, `UBOUND`, `SIZE`, `IS_CONTIGUOUS`, `IS_CONTIGUOUS_UP_TO`, and `SHAPE`.

## Important APIs/data structures

The exported helpers are `genLboundDim`, `genLbound`, `genUbound`, `genSizeDim`, `genSize`, `genIsContiguous`, `genIsContiguousUpTo`, and `genShape`. They operate primarily on descriptor boxes and result addresses or boxes. The `kind` operand is passed for result integer kind selection where required.

## Control flow

Each function gets the runtime callee, builds source filename/line operands for diagnostic-capable routines, adapts arguments, and emits a call. Dimension-specific `LBOUND` and `SIZE` return a scalar result. Whole-array `LBOUND`, `UBOUND`, and `SHAPE` fill caller-provided result storage. `UBOUND` with a `DIM` argument is intentionally absent because lowering rewrites it as `SIZE() + LBOUND() - 1`.

## Dependencies

The file depends on `Runtime/Inquiry.h`, `FIRBuilder.h`, `RTBuilder.h`, `flang/Runtime/inquiry.h`, and `flang/Runtime/support.h`.

## Integration points

Intrinsic lowering delegates to these helpers when descriptor inspection is needed at runtime, especially for assumed-shape, allocatable, pointer, or otherwise dynamic arrays. Contiguity helpers are also useful for argument handling and optimization-sensitive runtime decisions.

## Risks

Incorrect source-line argument positions would affect diagnostics. Result storage type and `kind` must match caller expectations. The file assumes callers choose scalar versus whole-result helper correctly and perform the `UBOUND(DIM=...)` rewrite outside this layer.

## Test/build signals

Tests should cover dynamic arrays with explicit and default lower bounds, `DIM` and non-`DIM` `LBOUND`/`SIZE`, whole `UBOUND`, `SHAPE` with different result kinds, and contiguity queries. Generated FIR should verify calls and result storage types.
