# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/LowerInvoke.h

Source group: `group-006247-7a5b6a7e3f2a`
Grouped report: `Docs/researches/groups/group-006247-7a5b6a7e3f2a_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/LowerInvoke.h`
Purpose: declares a function pass that rewrites `invoke` to `call`, making EH landing pads dead for later CFG cleanup. Important symbol: `LowerInvokePass::run(Function&, FunctionAnalysisManager&)`. Dependencies are only pass-manager types in the interface, but semantically this is for backends without unwinding support. Risk/study note: callers should expect to pair it with later cleanup like `simplifycfg`, as the comments describe.
