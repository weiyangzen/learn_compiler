# Research: sources/llvm-project/llvm/lib/Analysis/ImportedFunctionsInliningStatistics.cpp

Source group: `group-006254-d320d4cfa0f0`
Grouped report: `Docs/researches/groups/group-006254-d320d4cfa0f0_research.md`

## `sources/llvm-project/llvm/lib/Analysis/ImportedFunctionsInliningStatistics.cpp`
- Purpose: tracks and dumps statistics about inlining involving imported functions, mainly for ThinLTO diagnostics.
- Configuration: hidden CLI flag `-inliner-function-import-stats` with `basic` and `verbose` modes. “Imported” is detected solely from `thinlto_src_module` metadata.
- Main data flow: `createInlineGraphNode` interns per-function nodes by name, `recordInline` updates raw inline counts and a caller→callee graph, `setModuleInfo` counts all defined/imported functions, and `dump` emits summary and optional per-function detail.
- Real-inline computation: `calculateRealInlines` deduplicates `NonImportedCallers` and runs DFS from non-imported roots; `dfs` increments `NumberOfRealInlines` through reachable inlined callees, effectively measuring propagation into the importing module.
- Dependencies/integration: used by inline advisor code as an optional side-channel; relies on `Function`, `Module`, STL formatting, and LLVM sorting utilities.
- Risks/study notes: keys are function names, not stable `Function*`, because functions may disappear; name collisions across contexts are only safe as far as module naming rules permit. `dump` mutates state by calling `calculateRealInlines()` and clearing `NonImportedCallers`, so repeated dumps are not obviously idempotent from this file alone.
