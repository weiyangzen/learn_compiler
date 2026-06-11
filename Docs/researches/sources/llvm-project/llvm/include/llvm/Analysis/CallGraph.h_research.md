# Research: sources/llvm-project/llvm/include/llvm/Analysis/CallGraph.h

Source group: `group-006157-66d4ecd9bbca`
Grouped report: `Docs/researches/groups/group-006157-66d4ecd9bbca_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/CallGraph.h`
- Purpose: conservative module-level call graph analysis for legacy and new PM, including external-entry and external-call sentinel nodes.
- Important symbols: `CallGraph`, `CallGraphNode`, null-function external nodes (`ExternalCallingNode`, `CallsExternalNode`), mutators `removeFunctionFromModule`, `getOrInsertFunction`, `populateCallGraphNode`, `addToCallGraph`; `CallRecord` distinguishes abstract reference edges from real call-site edges via optional `WeakTrackingVH`.
- Dependencies/integration: built over IR `Module`/`Function`/`CallBase`, pass managers, and graph traits. Supports both analysis queries and in-place maintenance when transforms mutate functions.
- Risks: graph is a conservative superset, so clients must not treat absence/presence as exact call targets. Mutation APIs rely on reference-count bookkeeping (`NumReferences`) and require callers to keep nodes consistent before removing functions.
- Study notes: the null-node design is the main semantic trick; the graph intentionally models unknown callers and unknown callees separately.
