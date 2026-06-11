# Research: sources/llvm-project/llvm/lib/Analysis/CallPrinter.cpp

Source group: `group-006250-953ecb832da1`
Grouped report: `Docs/researches/groups/group-006250-953ecb832da1_research.md`

## `sources/llvm-project/llvm/lib/Analysis/CallPrinter.cpp`
- Purpose: DOT/viewer support for module call graphs, optionally annotated with relative “heat” and call-count edge labels.
- Important symbols/config:
  - CLI flags: `callgraph-heat-colors`, `callgraph-show-weights`, `callgraph-multigraph`, `callgraph-dot-filename-prefix`.
  - `CallGraphDOTInfo`: wraps `Module`, `CallGraph`, per-function aggregated caller frequency map, and optional BFI lookup.
  - `removeParallelEdges()` collapses duplicate edges unless multigraph mode is enabled.
  - `GraphTraits<CallGraphDOTInfo *>` starts at the external-caller node.
  - `DOTGraphTraits<CallGraphDOTInfo *>` provides labels, hidden-node logic, edge weight labels, and heat-color attributes.
  - Entrypoints: `doCallGraphDOTPrinting`, `viewCallGraph`, new PM passes `CallGraphDOTPrinterPass` / `CallGraphViewerPass`, legacy passes `CallGraphDOTPrinter` / `CallGraphViewer`.
- Dependencies: `CallGraph`, `BlockFrequencyInfo`, heat-color utilities, DOT graph writer, module/function analysis manager proxy.
- Integration role: visualization/debugging for call graph structure, with optional BFI-informed styling.
- Risks:
  - “Frequency” is static and derived from number of call sites/callers here, not real profile counts.
  - Parallel-edge removal mutates the temporary `CallGraph` used for display.
- Study notes: `LookupBFI` is plumbed through, but the visible heat computation here is based on aggregated call counts, not direct use of BFI per node.
