# Research: sources/llvm-project/flang/lib/Optimizer/Transforms/StackArrays.cpp

## Purpose

This file implements the `stack-arrays` optimization pass. It moves selected heap-allocated array temporaries from `fir.allocmem` to `fir.alloca` when data-flow analysis proves they are allocated and always freed within the same function. The goal is to reduce heap allocation overhead for temporary arrays while preserving lifetime and loop behavior.

## Important APIs and data structures

The pass class is `StackArraysPass`, derived from `fir::impl::StackArraysBase`.

`AllocationState` is the data-flow state for tracked SSA values: `Allocated`, `Freed`, or `Unknown`. `LatticePoint` maps values to allocation states and implements MLIR dense lattice operations. `AllocationAnalysis` is a `DenseForwardDataFlowAnalysis<LatticePoint>`.

`StackArraysAnalysisWrapper` caches, per function, an `AllocMemMap` from `fir.allocmem` operations to `InsertionPoint` values. `InsertionPoint` records either an operation or block where a replacement alloca should be inserted and whether stacksave/stackrestore is needed.

`AllocMemConversion` is the rewrite pattern that replaces a candidate `fir::AllocMemOp` with `fir::AllocaOp`.

Command-line knobs are `stack-arrays-max-allocs` and `stack-arrays-lifetime`.

## Control flow

`StackArraysPass::runOnOperation` obtains candidate operations from `StackArraysAnalysisWrapper`, creates a pattern over those operations, obtains module data layout and kind mapping for optional lifetime markers, and applies the conversion greedily.

The analysis first skips functions with no heap allocations or too many allocations. It runs MLIR sparse constant propagation and dead-code analysis so dense data-flow can reason about live blocks, then runs `AllocationAnalysis`.

`AllocationAnalysis::visitOperation` marks eligible array `fir.allocmem` results as allocated unless they have `fir.must_be_heap`; marks values as freed when a matching `fir.freemem` is seen through declares/converts; and propagates region result lattices to parent operations. The final lattice joins returns, unreachable exits, OpenMP terminators, and yields. Values that are `Freed` on all routes become candidates.

For each freed value, the analysis finds corresponding free operations and computes a safe alloca insertion point. The insertion point prefers the earliest location where allocation operands are available, while avoiding movement across OpenMP region boundaries, loops, and stackrestore scopes. If the old allocation is itself in a loop, the fallback may use stacksave/stackrestore when all frees are in the same block and no intervening alloca exists.

`AllocMemConversion` inserts the `fir.alloca`, optionally emits stacksave/stackrestore and lifetime markers, erases matching frees, converts the replacement to the old heap type if needed, and replaces the original allocation.

## Dependencies

The file depends on FIR builder helpers, low-level intrinsics for stack save/restore and lifetime markers, FIR attributes and types, MLIR data-flow framework, DLTI/data layout, func, LLVM, OpenMP dialects, loop interfaces, greedy pattern rewriting, and Flang data layout support.

## Integration points

The pass is a function pass intended after HLFIR has been lowered enough that array temporaries are represented as FIR heap allocations and frees. It complements `MemoryAllocation.cpp`, which can move stack allocations to the heap based on size or dynamic shape.

The pass integrates with OpenMP by respecting `OutlineableOpenMPOpInterface` alloca blocks and with LLVM lowering by optionally inserting LLVM stack intrinsics.

## Risks

The optimization is correctness-sensitive because moving heap storage to stack changes lifetime. The analysis only moves allocations proven freed on all exits, but aliasing and unusual control flow remain areas to watch. The code assumes called functions do not deallocate Flang-generated array temporaries, passing call operations through the transfer function.

Loop insertion is constrained. If alloca placement would be inside a loop, the pass either falls back, uses stacksave/stackrestore in narrow cases, or rejects the candidate. The lifetime marker path depends on data layout and only handles known byte sizes.

The max-allocation cutoff avoids compile-time blowups but can skip valid candidates in large functions.

## Test and build signals

Tests should cover successful heap-to-stack conversion, `fir.must_be_heap` preservation, allocations not freed on all paths, branches that join to `Unknown`, OpenMP-region placement, loop fallback with stacksave/stackrestore, lifetime marker emission, and max-allocation cutoff behavior. Build signals include MLIR data-flow APIs, OpenMP dialect interfaces, FIR data layout, and low-level intrinsic builder support.
