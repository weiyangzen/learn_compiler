# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/MetaRenamer.h

Source group: `group-006247-7a5b6a7e3f2a`
Grouped report: `Docs/researches/groups/group-006247-7a5b6a7e3f2a_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/MetaRenamer.h`
Purpose: declares a module pass that renames IR entities to metasyntactic names, typically after reduction/bugpoint. Important symbol: `MetaRenamerPass::run(Module&, ModuleAnalysisManager&)`. Integration role: obfuscation/sanitization of reduced testcases rather than optimization. Study note: behavior scope is intentionally broad (“rename everything”), but only the pass shell is exposed here.
