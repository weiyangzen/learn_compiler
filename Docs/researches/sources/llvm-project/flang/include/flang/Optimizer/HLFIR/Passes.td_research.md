# Research: sources/llvm-project/flang/include/flang/Optimizer/HLFIR/Passes.td

## Purpose
`Passes.td` defines the HLFIR pass registry surface: conversion from HLFIR to FIR, bufferization, intrinsic lowering/simplification, ordered assignment lowering, expression simplification, elemental inlining, assignment/copy-in inlining, and propagation of Fortran variable attributes.

## Important APIs/data structures
Pass definitions include `ConvertHLFIRtoFIR`, `BufferizeHLFIR`, `OptimizedBufferization`, `LowerHLFIRIntrinsics`, `LowerHLFIROrderedAssignments`, `SimplifyHLFIRIntrinsics`, `ExpressionSimplification`, `InlineElementals`, `InlineHLFIRAssign`, `InlineHLFIRCopyIn`, and `PropagateFortranVariableAttributes`. Options include `opt-empty-elementals`, `fuse-assignments`, `allow-new-side-effects`, `fp-maxmin-behavior`, and `only-scalar-rhs`.

## Control flow
MLIR TableGen converts these declarative pass records into C++ pass declarations and registration hooks. Pipeline code later sequences these passes to lower HLFIR expressions to memory-oriented FIR and to simplify or inline high-level operations.

## Dependencies
The file includes `mlir/Pass/PassBase.td`. Some generated declarations require types from HLFIR `Passes.h`, notably `Fortran::common::FPMaxminBehavior`.

## Integration points
The generated include is used by `HLFIR/Passes.h` and pipeline construction in optimizer pass setup. The pass names form command-line and pipeline syntax used by tests and tools.

## Risks
Changing pass names or option spellings breaks pipeline strings and tests. Options that permit new side effects or assignment fusion directly affect optimization legality and must be reflected in pass implementations.

## Test/build signals
TableGen generation and pass registration should succeed. Tool-level tests should verify pass names and options parse, and IR tests should cover each pass's intended lowering or simplification behavior.
