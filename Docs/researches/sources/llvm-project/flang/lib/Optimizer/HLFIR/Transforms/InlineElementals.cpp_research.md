# Research: sources/llvm-project/flang/lib/Optimizer/HLFIR/Transforms/InlineElementals.cpp

## Purpose

This file implements the `InlineElementalsPass`, which inlines simple chained `hlfir.elemental` expressions into their consuming `hlfir.apply` operations. It targets expression trees such as chained elemental arithmetic where the producer elemental has no independent lifetime beyond one apply and one destroy. The pass runs after HLFIR intrinsic simplification so that simplified intrinsic expressions can expose more inlining opportunities.

## Important APIs/Data Structures

`getTwoUses` is the key recognizer. It accepts an `hlfir::ElementalOp` only when the operation has exactly two users: one `hlfir::ApplyOp` and one `hlfir::DestroyOp`. It also rejects elementals that must produce a temporary via `hlfir::elementalOpMustProduceTemp`, and verifies that the elemental yield type matches the apply result type. `InlineElementalConversion` is an `mlir::OpRewritePattern<hlfir::ElementalOp>`. The rewrite uses `hlfir::inlineElementalOp` to clone/index the elemental body at the apply site.

## Control Flow

`InlineElementalConversion::matchAndRewrite` first calls `getTwoUses`. It then rejects ordered elementals, because the pass currently cannot prove that the apply context evaluates indices in a required order and without side effects. For a valid unordered elemental, it creates a `fir::FirOpBuilder`, inserts code after the consuming apply, inlines the elemental with the apply indices, replaces the apply with the yielded element value, and erases the cloned yield, destroy, and original elemental. `InlineElementalsPass::runOnOperation` registers this pattern and applies it greedily with region simplification disabled.

## Dependencies

The file depends on FIR builder support, HLFIR tools, FIR context utilities, HLFIR ops and pass declarations, MLIR IR mapping/pattern infrastructure, dialect conversion includes, greedy rewrite support, and LLVM type switching. It does not itself perform dialect conversion; the includes support the HLFIR helper machinery used by the inliner.

## Integration Points

The pass integrates with HLFIR expression optimization before bufferization. By replacing `hlfir.apply` users with scalar element computations, it can reduce expression temporaries and simplify later bufferization or assignment lowering. It must coordinate semantically with `OptimizedBufferization.cpp`, which also inlines elementals into assignment loops under stricter memory-effect checks.

## Risks

The main correctness risks are evaluation order and lifetime. Ordered elementals are intentionally skipped. Elementals requiring a temporary are skipped because finalization or other temporary semantics could be lost. The exact two-use requirement prevents inlining shared expressions. Type mismatch between the yielded element and apply result also blocks rewriting. Future changes should preserve cleanup erasure ordering: the destroy is removed only because the elemental result is fully eliminated.

## Test/Build Signals

Tests should cover successful inlining of an unordered elemental used by exactly one apply plus destroy, and refusal for ordered elementals, elementals with extra users, temporary-producing elementals, missing destroy/apply pairs, and yield/apply type mismatches. Build coverage requires HLFIR helper declarations for `inlineElementalOp` and `elementalOpMustProduceTemp`.
