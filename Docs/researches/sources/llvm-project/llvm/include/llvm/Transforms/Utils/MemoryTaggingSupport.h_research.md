# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/MemoryTaggingSupport.h

Source group: `group-006247-7a5b6a7e3f2a`
Grouped report: `Docs/researches/groups/group-006247-7a5b6a7e3f2a_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/MemoryTaggingSupport.h`
Purpose: shared infrastructure for HWASan and AArch64 stack tagging passes. Important symbols: `memtag::AllocaInfo`, `StackInfo`, `StackInfoBuilder`, lifetime/exit helpers like `forAllReachableExits`, support queries like `isSupportedLifetime`, stack-size/alignment helpers, debug annotation, register/slot readers, and tag increment logic. Dependencies span `LoopInfo`, `OptimizationRemarkEmitter`, `StackSafetyAnalysis`, `IRBuilder`, intrinsics, allocas, dominator/postdominator trees, and debug records. Risk/study note: the interface reveals substantial control-flow sensitivity around lifetimes and exits; incorrect lifetime coverage handling is explicitly guarded by the `forAllReachableExits` contract.
