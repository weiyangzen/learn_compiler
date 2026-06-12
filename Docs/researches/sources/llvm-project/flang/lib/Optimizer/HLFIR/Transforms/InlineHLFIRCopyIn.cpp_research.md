# Research: sources/llvm-project/flang/lib/Optimizer/HLFIR/Transforms/InlineHLFIRCopyIn.cpp

## Purpose

This file implements `InlineHLFIRCopyInPass`, an optimization that rewrites some `hlfir.copy_in` operations into explicit contiguity checks and element-wise copy loops. It targets trivial array inputs for cases where no copy-out back to the original argument is needed, avoiding heavier runtime copy-in machinery when the temporary is used only for intent-in style access and cleanup.

## Important APIs/Data Structures

`InlineCopyInConversion` is an `mlir::OpRewritePattern<hlfir::CopyInOp>`. It uses `hlfir::Entity` for input inspection, `fir::IsContiguousBoxOp` for contiguity, `hlfir::derefPointersAndAllocatables`, `hlfir::genShape`, `hlfir::getIndexExtents`, `builder.createHeapTemporary`, `hlfir::DeclareOp`, `hlfir::genLoopNest`, `hlfir::getElementAt`, and `hlfir::AssignOp`. It also edits the corresponding `hlfir::CopyOutOp` so that cleanup/deallocation still occurs for generated temporaries. The `no-inline-hlfir-copy-in` flag disables registration of the rewrite.

## Control Flow

The pattern rejects non-trivial element types, `copy_in` results whose `wasCopied` value lacks exactly one use, missing direct `hlfir.copy_out`, assumed-rank results, and cases where copy-out has an original variable to update. It then dereferences pointers and allocatables for the input variable and emits an `if` over contiguity. The then branch returns the original box or a reboxed pointer view with `wasCopied=false`. The else branch allocates a heap temporary, declares it, loops over the input extents, loads each input scalar, assigns it to the temporary element, boxes the temporary if needed, and returns `wasCopied=true`. After the conditional, it stores the result box to an alloca, rewrites the matching copy-out operands to use that storage and cleanup flag, and replaces the original copy-in results.

## Dependencies

The file depends on FIR builder utilities, HLFIR tools and ops, FIR type helpers, OpenMP workshare lowering decisions, MLIR pattern infrastructure, and greedy rewrite support. It emits new HLFIR operations, so a later lowering/conversion pass remains responsible for final FIR/runtime conversion.

## Integration Points

The pass runs in the HLFIR transformation pipeline before `ConvertToFIR.cpp` would lower `hlfir.copy_in` and `hlfir.copy_out` to runtime calls. It interacts directly with the paired copy-out operation by mutating its operands. Generated copy loops may use OpenMP workshare lowering if the surrounding pass policy says so.

## Risks

The optimization is intentionally limited to cases without actual copy-out because otherwise element-wise copy-back semantics and deallocation/finalization would be more complicated. It assumes the direct `wasCopied` user is the matching `hlfir.copy_out`, so intervening rewrites could block the pattern. Assumed-rank descriptors are skipped. Correctness depends on the updated copy-out still deallocating the temporary on the non-contiguous path and doing nothing on the contiguous path.

## Test/Build Signals

Tests should cover contiguous and non-contiguous branches, direct copy-out operand updates, rejection when copy-out must update an original variable, rejection for assumed-rank and non-trivial elements, pointer reboxing in the contiguous path, and disabling with `no-inline-hlfir-copy-in`. Build signals include availability of HLFIR loop/declare helpers and FIR box type APIs.
