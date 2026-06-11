# Research: sources/llvm-project/llvm/include/llvm/Analysis/InlineOrder.h

Source group: `group-006159-3db8503101fc`
Grouped report: `Docs/researches/groups/group-006159-3db8503101fc_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/InlineOrder.h`
- Purpose: abstraction for prioritizing call sites during inlining.
- Important symbols: abstract `InlineOrder` interface (`size`, `push`, `pop`, `erase_if`), factory APIs `getDefaultInlineOrder`/`getInlineOrder`, and plugin hook `PluginInlineOrderAnalysis`.
- Dependencies: reuses `InlineParams`, `FunctionAnalysisManager`, `ModuleAnalysisManager`, `Module`, and `CallBase`.
- Integration role: decouples inliner scheduling policy from inlining legality/profitability; plugins can inject custom orderers through `ModuleAnalysisManager`.
- Risks: plugin factory is a raw function pointer and must be non-null; ordering implementations own mutation semantics for stored `CallBase*`, so stale pointers are a correctness risk after IR mutation.
- Study notes: this header defines extension points, not policy; actual default ordering lives elsewhere.
