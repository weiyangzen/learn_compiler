# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/UnifyFunctionExitNodes.h

Source group: `group-006247-7a5b6a7e3f2a`
Grouped report: `Docs/researches/groups/group-006247-7a5b6a7e3f2a_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/UnifyFunctionExitNodes.h`
Purpose: declares a function pass ensuring at most one `return` and one `unreachable` per function. Important symbol: `UnifyFunctionExitNodesPass::run(Function&, FunctionAnalysisManager&)`. Integration role: CFG normalization useful for later analyses/transforms. Study note: the header includes old-PM `Pass.h`, suggesting this utility has historical integration beyond just the new PM.
