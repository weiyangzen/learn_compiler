# Research: sources/llvm-project/llvm/include/llvm/Analysis/DependenceGraphBuilder.h

Source group: `group-006158-9c6244c84a84`
Grouped report: `Docs/researches/groups/group-006158-9c6244c84a84_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/DependenceGraphBuilder.h`
- Purpose: abstract template builder for dependence-graph construction, separating generic graph-population algorithm from graph-specific node/edge types.
- Important symbols: `AbstractDependenceGraphBuilder<GraphType>`, `populate()`, phases like `createFineGrainedNodes`, `createDefUseEdges`, `createMemoryDependencyEdges`, `simplify`, `createPiBlocks`, and pure virtual hooks such as `createFineGrainedNode`, `createMemoryEdge`, `mergeNodes`.
- Dependencies: `DependenceInfo`, `BasicBlock`, `Instruction`, `DenseMap`, `EquivalenceClasses`, `SmallVector`.
- Integration role: reusable scaffolding for DDG/PDG-like graphs; builder owns instruction/node ordinal maps used for deterministic ordering and SCC/pi-block handling.
- Risks/study notes: complexity note is explicit: worst-case `O(N^2)`. Subclasses must preserve invariants around node ownership/destruction and “mergeable” semantics; mistakes here would corrupt graph structure rather than analysis facts.
