# Research: sources/llvm-project/flang/lib/Optimizer/HLFIR/Transforms/ExpressionSimplification.cpp

## Purpose

This file defines the `ExpressionSimplificationPass`, a small greedy HLFIR rewrite pass. Its only current simplification removes redundant `hlfir.char_trim` operations when the trimmed character value is used only by a character comparison and its matching destroy operation. The optimization is based on Fortran character comparison semantics, where shorter operands are padded with spaces, making `trim(x) == trim(y)` equivalent to comparing the original character values in the matched pattern.

## Important APIs/Data Structures

The helper templates `getFirstUser<UserOp>` and `getLastUser<UserOp>` inspect MLIR users in emitted-HLFIR order, compensating for the reverse order exposed by the user iterator. `EraseTrim` is an `mlir::OpRewritePattern<hlfir::CharTrimOp>`. It recognizes a `hlfir::CmpCharOp` and a `hlfir::DestroyOp` as the two users of a trim expression. The pass itself derives from `hlfir::impl::ExpressionSimplificationBase`.

## Control Flow

`ExpressionSimplificationPass::runOnOperation` builds a greedy rewrite configuration with region simplification disabled, registers `EraseTrim`, and applies the patterns greedily to the current operation. `EraseTrim::matchAndRewrite` counts uses of the trim result, identifies the first comparison user and last destroy user, and requires exactly two uses. When the pattern matches, it erases the destroy operation and replaces the trim result with the original character operand. If any condition fails, it reports match failure instead of modifying the IR.

## Dependencies

The file depends on `fir::FirOpBuilder` only through included builder support, HLFIR operation definitions, generated HLFIR pass declarations, and MLIR's greedy pattern rewrite driver. The actual rewrite is entirely local to HLFIR ops.

## Integration Points

The pass is meant to run before intrinsic lowering of character operations so that unnecessary `trim` runtime calls are avoided. It also fits before elementals are inlined or expressions are bufferized, because the pattern depends on seeing the `hlfir.char_trim`, `hlfir.cmpchar`, and `hlfir.destroy` relationship directly.

## Risks

The optimization is intentionally narrow. It assumes the trim value is used only by the comparison and destroy, and it depends on user ordering helpers whose comments encode an HLFIR emission-order convention. Extending this pattern to other comparison predicates or additional users would require proving that every use preserves the same padding semantics and that removing the destroy does not leak temporary storage. Region simplification is disabled to avoid unrelated control-flow changes during this local expression pass.

## Test/Build Signals

Useful tests should show `hlfir.char_trim` removal in character comparison patterns and non-removal when the trim has extra users, lacks a destroy, or is used by a non-comparison operation. Build signals are straightforward: the file must compile against generated HLFIR pass declarations and MLIR greedy rewrite APIs.
