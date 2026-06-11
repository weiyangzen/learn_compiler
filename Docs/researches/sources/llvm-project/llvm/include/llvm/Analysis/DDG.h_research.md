# Research: sources/llvm-project/llvm/include/llvm/Analysis/DDG.h

Source group: `group-006157-66d4ecd9bbca`
Grouped report: `Docs/researches/groups/group-006157-66d4ecd9bbca_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/DDG.h`
- Purpose: defines the Data Dependence Graph abstraction, node/edge taxonomy, graph builder, printers/analysis passes, and graph traits.
- Important symbols: node classes `DDGNode`, `RootDDGNode`, `SimpleDDGNode`, `PiBlockDDGNode`; edge class `DDGEdge` with `RegisterDefUse`, `MemoryDependence`, `Rooted`; generic `DependenceGraphInfo`; concrete `DataDependenceGraph`; builder `DDGBuilder`; loop analysis/printer passes.
- Dependencies/integration: built on `DirectedGraph`, `DependenceAnalysis`, `DependenceGraphBuilder`, loop-analysis infrastructure. It represents both register and memory dependences and compresses SCCs into pi-blocks.
- Risks: memory-dependence details are recomputed lazily from `DependenceInfo` rather than stored, so repeated queries may be costly; node merging/simplification rules depend on builder policy and same-basic-block constraints.
- Study notes: understand the abstraction hierarchy first: fine-grained instruction nodes, optional merged nodes, then pi-blocks for SCC condensation. The root node guarantees graph reachability for traversals.
