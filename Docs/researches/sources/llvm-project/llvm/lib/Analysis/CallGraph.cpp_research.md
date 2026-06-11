# Research: sources/llvm-project/llvm/lib/Analysis/CallGraph.cpp

Source group: `group-006250-953ecb832da1`
Grouped report: `Docs/researches/groups/group-006250-953ecb832da1_research.md`

## `sources/llvm-project/llvm/lib/Analysis/CallGraph.cpp`
- Purpose: builds and prints the legacy module call graph, including synthetic external caller/callee nodes and callback references.
- Important symbols/config:
  - `CallGraph::CallGraph(Module&)` initializes `ExternalCallingNode` and `CallsExternalNode`, then adds each function.
  - `addToCallGraph`, `populateCallGraphNode`: populate direct calls, indirect/external calls, and callback edges via `forEachCallbackFunction`.
  - `getOrInsertFunction`, `removeFunctionFromModule`, `invalidate`.
  - `CallGraphNode::{print, removeOneAbstractEdgeTo, replaceCallEdge}` manage node-edge mutation.
  - New PM pieces: `CallGraphAnalysis`, `CallGraphPrinterPass`, `CallGraphSCCsPrinterPass`.
  - Legacy pass: `CallGraphWrapperPass`.
- Dependencies: IR call/callback inspection, SCC iteration for printing, pass manager glue.
- Integration role: legacy call-graph analysis structure used by older passes and printers; distinct from `LazyCallGraph` used by the modern CGSCC manager.
- Risks:
  - Indirect calls conservatively target the external callee node.
  - Address-taken functions are assumed callable from outside unless filtered by callback rules.
  - `replaceCallEdge` does linear scans and has careful callback-edge maintenance; mutation-heavy clients must update consistently.
- Study notes: the synthetic nodes are central: one models unknown external callers into local functions, the other models local functions calling unknown external code.
