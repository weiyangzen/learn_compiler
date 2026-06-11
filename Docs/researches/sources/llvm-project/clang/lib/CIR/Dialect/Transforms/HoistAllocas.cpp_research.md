# Research: sources/llvm-project/clang/lib/CIR/Dialect/Transforms/HoistAllocas.cpp

Source group: `group-004868-6ae7eaa3046e`
Grouped report: `Docs/researches/groups/group-004868-6ae7eaa3046e_research.md`

## `sources/llvm-project/clang/lib/CIR/Dialect/Transforms/HoistAllocas.cpp`
- Purpose: hoists static `cir.alloca` ops to function entry blocks, matching the common “entry allocas” shape expected by later lowering/analysis.
- Important symbols: `process(ModuleOp, FuncOp)` walks each function body in post-order and moves non-entry, non-dynamic allocas before the entry block’s first op; `HoistAllocasPass::runOnOperation()` walks functions pre-order and skips recursing into them.
- Dependencies/integration: assumes `cir::FuncOp` bodies are present; mentions future nested function caveat; uses `TimeTraceScope` only for profiling, not behavior.
- Special behavior: if a hoisted alloca had `constant`, the pass clears it unconditionally. Comment explains this avoids downstream LLVM invariant-group metadata issues until optimization-level-aware preservation exists.
- Risks: no dominance or lifetime refinement beyond “static allocas go to entry”; dynamic allocas are deliberately untouched; if nested functions ever appear, current traversal strategy becomes insufficient.
- Study notes: this is a normalization/preparation pass. The `const` stripping comment is the key subtlety; otherwise the transformation is straightforward.
