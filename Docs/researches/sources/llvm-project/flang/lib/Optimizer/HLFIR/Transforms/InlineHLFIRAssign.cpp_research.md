# Research: sources/llvm-project/flang/lib/Optimizer/HLFIR/Transforms/InlineHLFIRAssign.cpp

## Purpose

This file defines `InlineHLFIRAssignPass`, which rewrites selected `hlfir.assign` operations into explicit element-wise loop nests. The primary path handles trivial-type array assignments and scalar broadcasts. An optional command-line-controlled path handles allocatable array assignments when the RHS is an `hlfir.expr`, using reallocation support and then performing element-wise stores.

## Important APIs/Data Structures

`InlineHLFIRAssignConversion` rewrites non-allocatable array LHS assignments. It uses `hlfir::Entity` to inspect RHS/LHS shape and element types, `fir::AliasAnalysis` and `fir::ArraySectionAnalyzer` to prove array-to-array safety, `hlfir::loadTrivialScalar` to pre-evaluate scalar RHS values, and `hlfir::genNoAliasArrayAssignment` to generate loops. `InlineAllocatableExprAssignConversion` handles `hlfir.expr` RHS to allocatable LHS when enabled by `inline-hlfir-allocatable-expr-assign`. It uses `fir::MutableBoxValue`, `fir::factory::genReallocIfNeeded`, `hlfir::genLoopNest`, `hlfir::getElementAt`, and `fir::factory::finalizeRealloc`.

## Control Flow

For regular assignments, the pattern rejects allocatable assignments, non-array LHS values, array RHS values when the pass option asks for scalar-only handling, non-trivial element types, element type mismatches, and possibly aliasing array-to-array assignments. If accepted, scalar RHS values are loaded before the loop to preserve Fortran assignment semantics such as `a = a(1)`. The pass then emits a no-alias array assignment loop and erases the original assign. For allocatable expression assignment, the pattern requires an allocatable/reference-to-box LHS, an array `hlfir.expr` RHS, matching trivial element types, and then uses the RHS shape to allocate or reallocate the LHS before assigning every element through a generated loop callback.

## Dependencies

The file depends on FIR alias and array-section analysis, FIR/HLFIR builder tools, mutable box utilities, FIR ops, OpenMP workshare lowering decisions, MLIR greedy rewrite infrastructure, and LLVM command-line/debug support. Access group attributes from FIR are preserved on generated scalar assignments.

## Integration Points

This pass sits before general conversion to FIR and before runtime-based assignment lowering can take over. It can reduce runtime `Assign` calls and expose loops to later optimization, including OpenMP workshare lowering via `flangomp::shouldUseWorkshareLowering`. It is complementary to optimized bufferization: both produce loop nests but match different HLFIR shapes.

## Risks

Array assignment inlining is correct only when RHS evaluation before LHS definition is respected and no unsafe aliasing exists. The code is conservative, but extending alias handling could easily break overlapping section cases. Allocatable expression assignment is behind a flag and only handles trivial matching element types; shape, lower-bound, length-parameter, and finalization behavior are delegated to mutable box reallocation helpers. The file explicitly notes missing heuristics for code size and profitability.

## Test/Build Signals

Tests should verify array-to-array inlining with no alias, scalar broadcast with preloaded RHS, preservation of access groups, OpenMP workshare decisions, rejection of possibly aliasing sections, and optional allocatable expression assignment when the flag is enabled. Build signals include successful linkage with FIR analysis, HLFIR tools, mutable box helpers, and OpenMP pass utilities.
