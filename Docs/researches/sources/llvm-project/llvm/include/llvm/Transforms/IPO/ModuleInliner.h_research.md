# Research: sources/llvm-project/llvm/include/llvm/Transforms/IPO/ModuleInliner.h

Source group: `group-006244-73838c58387e`
Grouped report: `Docs/researches/groups/group-006244-73838c58387e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/IPO/ModuleInliner.h`
- Purpose: module-level inliner variant that considers calls across the whole module rather than SCC-by-SCC.
- Important symbols: `ModuleInlinerPass`, constructor knobs `InlineParams`, `InliningAdvisorMode`, `ThinOrFullLTOPhase`, and private `getAdvisor`.
- Dependencies/integration: module pass using the same advisor/cost infrastructure as other inliners but with different traversal/scheduling scope.
- Risks/study notes: comments highlight module-wide heuristics such as priority ordering as the reason this exists separately from SCC inlining.
