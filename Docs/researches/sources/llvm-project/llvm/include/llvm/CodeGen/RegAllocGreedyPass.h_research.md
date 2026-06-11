# Research: sources/llvm-project/llvm/include/llvm/CodeGen/RegAllocGreedyPass.h

Source group: `group-006178-db9101afa833`
Grouped report: `Docs/researches/groups/group-006178-db9101afa833_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/RegAllocGreedyPass.h`
Declares the greedy allocator pass wrapper. `RAGreedyPass::Options` carries allocator filtering, `run` integrates with `MachineFunctionAnalysisManager`, and the pass requires `NoPHIs` while clearing `IsSSA`; it depends on `RegAllocCommon`, `RegAllocFast.h`, and PM APIs. Integration role: new-PM entrypoint for the main LLVM greedy register allocator. Risk/study note: header uses `using namespace llvm;` at global scope, which is atypical and can widen namespace pollution for includers.
