# Research: sources/llvm-project/flang/lib/Optimizer/HLFIR/Transforms/OptimizedBufferization.cpp

## Purpose

This file defines `OptimizedBufferizationPass`, which performs targeted HLFIR bufferization optimizations before the catch-all bufferization pass. It avoids unnecessary temporaries in specific safe cases: assigning an elemental expression directly into its destination, broadcasting a scalar RHS into an array LHS, and evaluating `hlfir.evaluate_in_memory` directly into an assignment LHS or into a temporary expression.

## Important APIs/Data Structures

`ElementalAssignBufferization` matches `hlfir.elemental` used by exactly one `hlfir.assign` and one `hlfir.destroy`. Its `MatchInfo` stores the destination array, assignment, and destroy. The pass uses MLIR `MemoryEffects::EffectInstance`, `mlir::AliasAnalysis` plus `fir::AliasAnalysis`, `fir::ArraySectionAnalyzer`, `mlir::DominanceInfo`, and helper functions such as `getEffectsBetween`, `haveNonAddressableEffectsConflict`, and `containsReadOrWriteEffectOn`. `BroadcastAssignBufferization` handles scalar-to-array assignment. `EvaluateIntoMemoryAssignBufferization` handles `hlfir::EvaluateInMemoryOp` and delegates to `tryUsingAssignLhsDirectly` when possible.

## Control Flow

`ElementalAssignBufferization::findMatch` verifies the two-use pattern, rejects temporary-required elementals, requires an array assignment destination with trivial elements and no allocatable reallocation, gathers effects in the elemental and assignment, rejects unknown or conflicting effects, proves reads of the destination are aligned with elemental indices or disjoint, and checks effects between the elemental and assignment. The rewrite then generates a loop nest at the assignment, inlines the elemental body into the loop, assigns the yielded element to the destination element, preserves access groups, and erases the old elemental, assign, and destroy. `BroadcastAssignBufferization` creates a loop nest over the LHS shape and assigns the scalar to each element, flattening simply contiguous multidimensional arrays when profitable. `EvaluateIntoMemoryAssignBufferization` first tries to compute directly into a contiguous non-character LHS with no aliasing region effects; otherwise it computes into a new temp and replaces the op with `hlfir.as_expr`.

## Dependencies

The file depends on FIR alias analysis, FIR array-section analysis, FIR builder tools, HLFIR dialect/tools/ops, OpenMP workshare lowering decisions, FIR optimizer utilities, MLIR dominance/alias/side-effect interfaces, greedy pattern rewriting, and LLVM type switching/debug support. It assumes common subexpression elimination has already run, as stated in the file header.

## Integration Points

This pass should run before general HLFIR bufferization so it can replace expression temporaries with direct loops or LHS evaluation. It cooperates with later assignment lowering by emitting regular `hlfir.assign` inside loops. It also communicates with OpenMP workshare lowering and preserves FIR access group attributes. Its alias/effect conservatism is designed to avoid breaking Fortran evaluation semantics before lower passes erase HLFIR abstractions.

## Risks

The main risks are false negatives and semantic regressions from effect analysis. Unknown memory effects, non-addressable resource conflicts, possibly aliasing writes, allocatable reallocation, non-trivial element types, and non-contiguous LHS values cause the pass to bail out. The elemental direct-assignment transform is only safe when loop-carried dependencies are absent or aligned. The direct evaluate-into-LHS optimization must reject character truncation/padding cases and any region that may read or write the LHS. Flattening arrays assumes simple contiguity and fixed shape handling for references.

## Test/Build Signals

Tests should cover in-place elemental assignment, rejection on writes or unsafe reads, disjoint and identical array-section handling, scalar broadcast with flattened contiguous arrays, preservation of access groups, direct evaluate-in-memory into LHS, fallback to temp/as_expr, and OpenMP workshare loop generation. Build signals include availability of MLIR alias/effect analyses and FIR alias analysis registration through `aliasAnalysis.addAnalysisImplementation`.
