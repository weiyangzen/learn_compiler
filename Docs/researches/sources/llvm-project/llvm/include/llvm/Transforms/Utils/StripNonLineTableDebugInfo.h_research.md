# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/StripNonLineTableDebugInfo.h

Source group: `group-006247-7a5b6a7e3f2a`
Grouped report: `Docs/researches/groups/group-006247-7a5b6a7e3f2a_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/StripNonLineTableDebugInfo.h`
Purpose: declares a module pass that removes debug info except line-table information. Important symbol: `StripNonLineTableDebugInfoPass::run(Module&, ModuleAnalysisManager&)`. Integration role: debug-info size reduction while preserving source line mapping. Study note: ABI/runtime behavior is unaffected; this is debug metadata shaping.
