# Research: sources/llvm-project/llvm/include/llvm/Transforms/IPO/ProfiledCallGraph.h

Source group: `group-006244-73838c58387e`
Grouped report: `Docs/researches/groups/group-006244-73838c58387e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/IPO/ProfiledCallGraph.h`
- Purpose: data structure for building a profiled call graph from flat or context-sensitive sample profiles.
- Important symbols: `ProfiledCallGraphNode`, `ProfiledCallGraphEdge`, `ProfiledCallGraph`, `trimColdEges`, and `GraphTraits` specializations.
- Dependencies/integration: built from `SampleProfileMap` or `SampleContextTracker`; uses synthetic root edges to ensure graph reachability and accumulates edge weights across repeated edges.
- Risks/study notes: edge ordering is by callee name only, not weight, to maintain stable set semantics per caller; context-sensitive constructor deliberately ignores some call-target samples to avoid conflicts with context edges in cyclic SCCs.
