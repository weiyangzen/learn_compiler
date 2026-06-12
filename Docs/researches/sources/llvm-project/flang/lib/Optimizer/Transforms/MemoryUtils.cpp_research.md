# Research: sources/llvm-project/flang/lib/Optimizer/Transforms/MemoryUtils.cpp

## Purpose

This file provides shared utilities for replacing `fir.alloca` operations with another allocation form and inserting matching deallocations. It is used by allocation policy passes that need to transform memory placement while preserving lifetime across MLIR regions, blocks, and loops.

## Important APIs and data structures

The exported API is `fir::replaceAllocas`, which takes a rewriter, parent operation, a `MustRewriteCallBack`, an `AllocaRewriterCallBack`, and a `DeallocCallBack`.

Internal implementation is split between `BlockCycleDetector` and `AllocaReplaceImpl`. `BlockCycleDetector` caches whether a block can cycle back to itself before deallocation. `AllocaReplaceImpl` finds deallocation points, checks dominance, invokes the allocation replacement callback, replaces uses, and emits direct or indirect deallocation code.

Supporting helpers include `allocaIsInCycleImpl`, `terminatorYieldsMemory`, and `isRegionTerminator`.

## Control flow

`fir::replaceAllocas` first checks that the parent operation owns nested allocas. It saves the insertion point, constructs `AllocaReplaceImpl`, walks nested `fir.alloca` operations, and calls `impl.replace` for allocas selected by the predicate.

`findDeallocationPointsAndOwner` identifies the alloca's owning region and default deallocation points as region terminators without successors. It refuses to rewrite OpenACC/OpenMP recipe regions whose terminators yield memory because freeing before recipe inlining could cause use-after-free. If no usable exit points exist, it declines the rewrite.

The same routine checks whether the alloca dominates all deallocation points and whether the alloca block is in a block-cycle before exits. If not, it adds the alloca itself as an extra deallocation point so an indirect pointer slot can avoid leaks on repeated execution.

`replace` inserts the replacement allocation after the original alloca, converts it to the original type, emits direct deallocations when allocation dominates all deallocation points, otherwise calls `genIndirectDeallocation`, and finally replaces the original alloca.

`genIndirectDeallocation` creates an entry-block pointer variable initialized to null, stores the replacement allocation address into it, and at each deallocation point conditionally frees the pointer if non-null.

## Dependencies

The file depends on `MemoryUtils.h`, FIR builder helpers, `fir::AllocaOp`, `fir::IfOp`, `fir::StoreOp`, `fir::LoadOp`, `fir::ZeroOp`, FIR conversion helpers, MLIR dominance analysis, OpenACC/OpenMP recipe interfaces, and LLVM container utilities.

## Integration points

`MemoryAllocation.cpp` uses this utility to replace stack allocations with heap allocations. Other passes can provide different allocation and deallocation callbacks while reusing the same lifetime and CFG reasoning. The utility is intentionally callback-driven so it does not hard-code `fir.allocmem` or `fir.freemem`.

## Risks

Region and block CFG modeling is deliberately limited. The block-cycle detector does not perform full inter-region CFG analysis and only reasons about block successors inside the owning region. False positives lead to indirect deallocation, which is safe but more verbose. False negatives could leak or free too late.

OpenACC/OpenMP recipe handling is conservative and returns no rewrite for memory-yielding terminators. The comment says this likely needs redesign or special handling in the OpenACC/OpenMP path.

The indirect deallocation path relies on pointer-to-integer comparison because FIR lacks a direct pointer comparison operation. It also assumes two deallocation points cannot be reached without going through the alloca, so it does not reset the pointer after freeing.

## Test and build signals

Tests should exercise direct exit deallocation, multi-exit regions, loop/back-edge cases requiring indirect deallocation, non-owned allocas, OpenACC/OpenMP recipe bailouts, and cases with unreachable terminators. Build signals include `MemoryUtils.h` callback type consistency and availability of OpenACC recipe interfaces in MLIR.
