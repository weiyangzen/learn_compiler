# Research: sources/llvm-project/flang/lib/Optimizer/Transforms/StackReclaim.cpp

## Purpose

This file implements a pass that inserts stack save and restore operations around FIR loops containing stack allocations. Its goal is to reclaim stack space used by `fir.alloca` operations inside loop regions at the end of each loop iteration or loop body execution.

## Important APIs and data structures

The pass class is `StackReclaimPass`, derived from `fir::impl::StackReclaimBase`.

The key builder APIs are `fir::FirOpBuilder::genStackSave` and `fir::FirOpBuilder::genStackRestore`. The pass searches for `fir::DoLoopOp` and nested `fir::AllocaOp`.

## Control flow

`runOnOperation` creates a FIR builder using the operation and its kind mapping. It walks all `fir::DoLoopOp` operations. For each loop, if the loop region contains any `fir::AllocaOp`, it inserts a stacksave at the start of the first block in the loop region and inserts a stackrestore immediately before the terminator of the last block in the loop region.

Loops without allocas are left unchanged.

## Dependencies

The file depends on FIR builder support, FIR dialect operations, Flang pass definitions, kind mapping support, and MLIR LLVM dialect stack intrinsics through the builder.

## Integration points

This pass can run after transformations have introduced stack allocations inside `fir.do_loop` regions, including optimizations that move temporary arrays to stack. It creates lower-level stack intrinsics that later lowering must preserve to LLVM IR.

## Risks

The pass applies a simple structural rule and does not distinguish dynamic from static allocas or reason about nested control-flow exits. It inserts the restore before the last block terminator, which assumes that all relevant loop exits route through that terminator. If loop regions contain complex control flow, early exits, or allocas whose lifetime must extend past the terminator, stackrestore placement needs scrutiny.

Nested loops with allocas may receive nested stack save/restore pairs, which should be valid but can affect generated code size.

## Test and build signals

Tests should verify insertion around loops with allocas, no insertion for loops without allocas, placement before terminators, and nested-loop behavior. Build signals include `FirOpBuilder` stack intrinsic generation and generated pass base availability.
