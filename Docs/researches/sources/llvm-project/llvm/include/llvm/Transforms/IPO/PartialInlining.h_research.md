# Research: sources/llvm-project/llvm/include/llvm/Transforms/IPO/PartialInlining.h

Source group: `group-006244-73838c58387e`
Grouped report: `Docs/researches/groups/group-006244-73838c58387e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/IPO/PartialInlining.h`
- Purpose: declares a module pass for partial inlining, typically outlined in comments as inlining an outer `if`/prefix of a callee.
- Important symbols: `PartialInlinerPass::run(Module &, ModuleAnalysisManager &)`.
- Dependencies/integration: module pass surface only.
- Risks/study notes: no public options here, so tuning is elsewhere; because it rewrites function structure rather than only call edges, downstream size/profile passes likely care about ordering.
