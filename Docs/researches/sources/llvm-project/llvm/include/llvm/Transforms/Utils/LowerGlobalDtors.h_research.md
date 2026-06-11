# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/LowerGlobalDtors.h

Source group: `group-006247-7a5b6a7e3f2a`
Grouped report: `Docs/researches/groups/group-006247-7a5b6a7e3f2a_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/LowerGlobalDtors.h`
Purpose: pass declaration for lowering `@llvm.global_dtors` into constructor-time registration wrappers using `__cxa_atexit`. Important symbol: `LowerGlobalDtorsPass::run(Module&, ModuleAnalysisManager&)`. Integration role: module-level ABI/runtime lowering for targets or pipelines that want explicit destructor registration. Risk/study note: all behavior details are in implementation; the contract here is just module pass shape and transformation intent.
