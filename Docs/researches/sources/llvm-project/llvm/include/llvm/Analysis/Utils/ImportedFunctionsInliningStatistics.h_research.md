# Research: sources/llvm-project/llvm/include/llvm/Analysis/Utils/ImportedFunctionsInliningStatistics.h

Source group: `group-006163-537902d015ad`
Grouped report: `Docs/researches/groups/group-006163-537902d015ad_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/Utils/ImportedFunctionsInliningStatistics.h`
- **Purpose:** Tracks ThinLTO/import-related inlining statistics, especially distinguishing raw imported-function inlines from inlines that ultimately reach the importing module.
- **Important symbols/configuration:** `ImportedFunctionsInliningStatistics` with inner `InlineGraphNode` storing `InlinedCallees`, `NumberOfInlines`, `NumberOfRealInlines`, `Imported`, `Visited`. Public APIs: `setModuleInfo`, `recordInline`, `dump`. Sorting uses `SortedNodesTy` over `StringMap` entries. `InlinerFunctionImportStatsOpts` selects `No`, `Basic`, or `Verbose`.
- **Dependencies:** `SmallVector`, `StringMap`, `StringRef`, `Module`, `Function`, STL containers, smart pointers.
- **Integration role:** Observability/diagnostics utility for the inliner and ThinLTO workflows, not an optimization itself.
- **Risks:** Graph correctness depends on all relevant inlines being recorded. The design uses stable heap-allocated nodes because callees are stored as raw pointers in adjacency lists; that stability requirement is explicitly called out. Statistics are directional and depend on DFS marking from non-imported callers.
- **Study notes:** “Real inlines” means reachability into non-imported code after chains of bottom-up inlining, which is a more meaningful ThinLTO outcome metric than raw direct inline count.
