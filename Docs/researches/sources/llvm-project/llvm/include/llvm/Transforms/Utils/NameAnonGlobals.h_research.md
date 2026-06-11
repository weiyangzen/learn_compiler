# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/NameAnonGlobals.h

Source group: `group-006247-7a5b6a7e3f2a`
Grouped report: `Docs/researches/groups/group-006247-7a5b6a7e3f2a_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/NameAnonGlobals.h`
Purpose: declares a required module pass that gives names to anonymous globals, primarily for ThinLTO addressability. Important symbol: `NameAnonGlobalPass::run(Module&, ModuleAnalysisManager&)`. Integration role: module hygiene and cross-module reference stability. Study note: contrasts with `MetaRenamer`; this one preserves usability rather than obscuring names.
