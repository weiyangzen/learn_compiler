# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/StripConvergenceIntrinsics.h

Source group: `group-006247-7a5b6a7e3f2a`
Grouped report: `Docs/researches/groups/group-006247-7a5b6a7e3f2a_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/StripConvergenceIntrinsics.h`
Purpose: declares a function pass that strips convergence intrinsics and operand bundles once CFG-modifying IR work is done. Important symbol: `StripConvergenceIntrinsicsPass::run(Function&, FunctionAnalysisManager&)`. Integration role: cleanup/simplification for convergence metadata/intrinsics. Study note: the comment makes scope explicit: these constructs are only useful during IR CFG transformations.
