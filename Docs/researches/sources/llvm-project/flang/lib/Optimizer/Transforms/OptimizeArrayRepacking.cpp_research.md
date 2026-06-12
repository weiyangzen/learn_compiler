# Research: sources/llvm-project/flang/lib/Optimizer/Transforms/OptimizeArrayRepacking.cpp

## Purpose

This file implements a small FIR optimization pass that removes redundant array packing and unpacking. If the source of `fir.pack_array` is provably contiguous, the pass replaces the pack result with the original array. If an unpack operation has identical temporary and original operands, it erases the no-op unpack.

## Important APIs and data structures

The pass class is `OptimizeArrayRepackingPass`, derived from `fir::impl::OptimizeArrayRepackingBase`.

Two rewrite patterns do the work: `PackingOfContiguous`, an `OpRewritePattern<fir::PackArrayOp>`, and `NoopUnpacking`, an `OpRewritePattern<fir::UnpackArrayOp>`.

The key external query is `hlfir::isSimplyContiguous(box, !op.getInnermost())`.

## Control flow

`OptimizeArrayRepackingPass::runOnOperation` runs on `mlir::func::FuncOp`. It constructs a greedy rewrite pattern set, disables region simplification, enables top-down traversal, inserts the two patterns, and applies them greedily.

`PackingOfContiguous::matchAndRewrite` reads the pack source array. If HLFIR tools can prove the source is simply contiguous under the operation's innermost setting, it replaces the whole pack operation with the source box.

`NoopUnpacking::matchAndRewrite` checks whether `op.getTemp()` and `op.getOriginal()` are the same SSA value. If so, it erases the unpack.

## Dependencies

The file depends on HLFIR tools, FIR dialect ops, FIR support utilities, Flang pass definitions, and MLIR greedy pattern rewriting. It is purely a rewrite pass and does not require analysis state.

## Integration points

This pass fits after lowering has introduced `fir.pack_array` and `fir.unpack_array`, and before later cleanups or code generation consume those temporary array operations. It is especially useful after other transformations have made contiguity visible.

Top-down traversal is chosen so pack operations are optimized before their users, which can expose no-op unpack operations in the same greedy rewrite run.

## Risks

Correctness depends on `hlfir::isSimplyContiguous` accurately modeling the contiguity condition, including the operation's `innermost` flag. An overly optimistic contiguity result would remove a necessary copy. An overly conservative result only misses an optimization.

The pass intentionally disables region simplification and treats greedy non-convergence as a debug-only diagnostic, not a hard pass failure. This means unexpected non-convergence may be easy to miss without debug logging.

## Test and build signals

Tests should check removal of packs for contiguous sources, retention for non-contiguous or uncertain sources, follow-on erasure of no-op unpacks, and top-down behavior with nested pack users. Build signals include HLFIR tool availability and generated pass definitions in `Passes.h.inc`.
