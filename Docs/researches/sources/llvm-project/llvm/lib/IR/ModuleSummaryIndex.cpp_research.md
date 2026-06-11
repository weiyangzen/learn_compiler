# Research: sources/llvm-project/llvm/lib/IR/ModuleSummaryIndex.cpp

Source group: `group-006352-19aa634f9542`
Grouped report: `Docs/researches/groups/group-006352-19aa634f9542_research.md`

## `sources/llvm-project/llvm/lib/IR/ModuleSummaryIndex.cpp`
Purpose: implements ThinLTO/module-summary index behavior, index flags, attribute propagation, importability checks, SCC dumping, and DOT export. Important symbols/configuration: CLI opts `always-rename-promoted-locals`, `propagate-attrs`, `import-constants-with-refs`; methods such as `propagateAttributes`, `canImportGlobalVar`, `getFlags/setFlags`, and `exportToDot`.
Dependencies/integration: operates on `ValueInfo`, `FunctionSummary`, `GlobalVarSummary`, alias summaries, preserved-symbol sets, and SCC iteration for combined-index workflows. Risks/study notes: readonly/writeonly/DSOLocal propagation is conservative and GUID-collision aware; DOT emission duplicates edges for multi-definition/linkonce cases by design.
