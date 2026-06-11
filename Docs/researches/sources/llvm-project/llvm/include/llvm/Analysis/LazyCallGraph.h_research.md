# Research: sources/llvm-project/llvm/include/llvm/Analysis/LazyCallGraph.h

Source group: `group-006159-3db8503101fc`
Grouped report: `Docs/researches/groups/group-006159-3db8503101fc_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/LazyCallGraph.h`
- Purpose: major new-PM interprocedural analysis that models both direct calls and potential calls via references, enabling stable CGSCC traversal and mutation-aware updates.
- Important symbols: `LazyCallGraph`; nested `Node`, `Edge`, `EdgeSequence`, `SCC`, `RefSCC`; mutation APIs on `RefSCC` and graph-level APIs such as `buildRefSCCs`, `insertEdge/removeEdge`, `removeDeadFunctions`, `addSplitFunction`; analysis/pass wrappers `LazyCallGraphAnalysis`, printer passes.
- Dependencies: IR/module/pass manager infrastructure, `TargetLibraryInfo`, allocators, graph traits, dense maps/sets, optional mutation callbacks.
- Integration role: core call-graph substrate for CGSCC optimizations like inlining and outlining. The explicit distinction between ref edges and call edges lets LLVM preserve safe bottom-up traversal under many local transformations.
- Risks: API is mutation-heavy and correctness-sensitive. Many methods have strict preconditions about SCC/RefSCC relationships and can be expensive (`insertIncomingRefEdge`, ancestor checks, internal edge removals). Node/edge objects can become “dead” rather than disappearing immediately, so stale pointers are a concern.
- Study notes: key conceptual split is SCC over call edges vs RefSCC over reference edges. Read comments around traversal invariants and mutation APIs carefully; this header is both data model and update protocol.
