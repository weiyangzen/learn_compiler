# Research: sources/llvm-project/llvm/include/llvm/Analysis/CGSCCPassManager.h

Source group: `group-006157-66d4ecd9bbca`
Grouped report: `Docs/researches/groups/group-006157-66d4ecd9bbca_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/CGSCCPassManager.h`
- Purpose: core new-pass-manager infrastructure for traversing and mutating call-graph SCCs in post-order using `LazyCallGraph`.
- Important symbols/config: `CGSCCAnalysisManager`, `CGSCCPassManager`, `CGSCCUpdateResult` mutation channel, module/SCC/function analysis proxies, adaptors `ModuleToPostOrderCGSCCPassAdaptor` and `CGSCCToFunctionPassAdaptor`, rerun control `ShouldNotRunFunctionPassesAnalysis`, repeated devirtualization wrapper `DevirtSCCRepeatedPass`.
- Dependencies/integration: tightly coupled to `LazyCallGraph`, pass-manager templates, invalidation proxies, and function/module analysis managers. This is the glue enabling IPO passes to update graph structure while preserving pass ordering guarantees.
- Risks: graph mutation semantics are subtle; passes must report SCC/refinement changes through `CGSCCUpdateResult` or traversal/invalidation can go stale. The file also notes layering concerns around inliner history stored in `InlinedInternalEdges`.
- Study notes: the large comment is essential reading. The two key invariants are “sink downward as refined” and “enqueue in post-order including current entity”.
