# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/Mem2Reg.h

Source group: `group-006247-7a5b6a7e3f2a`
Grouped report: `Docs/researches/groups/group-006247-7a5b6a7e3f2a_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/Mem2Reg.h`
Purpose: declares the new-pass-manager wrapper around alloca promotion. Important symbol: `PromotePass::run(Function&, FunctionAnalysisManager&)`. Integration role: thin pass front-end over the lower-level `PromoteMemToReg` utility. Study note: no policy is exposed here beyond pass registration and ABI visibility.
