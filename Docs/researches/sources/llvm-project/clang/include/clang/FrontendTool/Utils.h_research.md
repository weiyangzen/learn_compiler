# Research: sources/llvm-project/clang/include/clang/FrontendTool/Utils.h

Source group: `group-004803-90130392681e`
Grouped report: `Docs/researches/groups/group-004803-90130392681e_research.md`

## `sources/llvm-project/clang/include/clang/FrontendTool/Utils.h`
- Purpose: top-level frontend-tool helpers separated from `Frontend` to reduce dependencies.
- Important symbols: `CreateFrontendAction(CompilerInstance&)` and `ExecuteCompilerInvocation(CompilerInstance*)`.
- Integration/risk/study notes: this is the boundary most driver/tool entrypoints use to translate `FrontendOptions` into a concrete action and run it. No implementation here, but the API marks the handoff from configured compiler instance to action execution.
