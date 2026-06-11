# Research: sources/llvm-project/llvm/lib/DebugInfo/LogicalView/Core/LVReader.cpp

Source group: `group-006325-28a09a7e7e2a`
Grouped report: `Docs/researches/groups/group-006325-28a09a7e7e2a_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/LogicalView/Core/LVReader.cpp`
Purpose: orchestrate logical-view construction, validation, selection, sorting, and printing. Important symbols are global `CurrentReader`, `checkIntegrityScopesTree()` for duplicate-node detection, `LVSplitContext` for per-CU output files, tag-driven `createElement()`, `doLoad()`, `doPrint()`, and `printScopes()/printMatchedElements()`. Dependencies are `LVScope`, filesystem/output helpers, patterns/options, and reader-specific virtual hooks like `createScopes()`; integration-wise this is the central framework class specialized by DWARF/CodeView readers. Risks/study notes: element creation is option-sensitive (for example symbol tags may be skipped entirely), and the singleton/current-reader model is stateful rather than thread-safe.
