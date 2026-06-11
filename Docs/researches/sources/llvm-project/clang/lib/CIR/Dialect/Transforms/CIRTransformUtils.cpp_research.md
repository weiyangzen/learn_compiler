# Research: sources/llvm-project/clang/lib/CIR/Dialect/Transforms/CIRTransformUtils.cpp

Source group: `group-004867-cde25a9c8690`
Grouped report: `Docs/researches/groups/group-004867-cde25a9c8690_research.md`

## `sources/llvm-project/clang/lib/CIR/Dialect/Transforms/CIRTransformUtils.cpp`
- Provides shared transform helpers used by other CIR passes.
- Important symbols:
  - `collectUnreachable(...)` walks nested regions, computes CFG reachability per region with `llvm::depth_first_ext`, and collects ops in unreachable blocks.
  - `replaceCallWithTryCall(...)` converts a throwing `cir.call` into `cir.try_call`, splitting the block, wiring normal/unwind successors, copying safe attributes, replacing result uses, and erasing the original op.
- Dependencies are CIR transform utils/types, MLIR rewriter APIs, and LLVM DFS utilities.
- Integration role: reusable utilities for CFG/EH transformations, especially exception-aware lowering and cleanup passes.
- Risks:
  - `replaceCallWithTryCall` assumes `callOp.getNothrow()` is false and only handles single-result call shapes visible here.
  - Attribute-copying uses an exclusion list; newly added call attributes may need review to avoid accidental omission or invalid carry-over.
- Study notes:
  - This is a good entry point for understanding how CIR models exceptional control flow at the CFG level.
