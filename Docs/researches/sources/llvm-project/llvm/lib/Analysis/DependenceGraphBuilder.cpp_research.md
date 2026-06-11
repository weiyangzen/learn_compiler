# Research: sources/llvm-project/llvm/lib/Analysis/DependenceGraphBuilder.cpp

Source group: `group-006252-77ffdf067254`
Grouped report: `Docs/researches/groups/group-006252-77ffdf067254_research.md`

## `sources/llvm-project/llvm/lib/Analysis/DependenceGraphBuilder.cpp`
- Purpose: shared template implementation for building dependence graphs such as DDG/PDG from instruction regions.
- Key symbols:
  - `AbstractDependenceGraphBuilder<G>` stages: `computeInstructionOrdinals`, `createFineGrainedNodes`, `createDefUseEdges`, `createMemoryDependencyEdges`, `simplify`, `createPiBlocks`, `createAndConnectRootNode`, `sortNodesTopologically`.
  - Uses node/edge ordinals to preserve program order during restructuring.
- Dependencies/integration:
  - Templated over graph type; explicitly instantiated for `DataDependenceGraph` and `DependenceGraphInfo<DDGNode>`.
  - Uses `DependenceInfo::depends()` to create memory edges and SCC traversal to form pi-blocks.
- Important behavior:
  - Def-use edges deduplicate per source node/target node.
  - Memory edges reverse direction when dependence vectors prove `>` at first ordered level; confused dependences create edges both ways.
  - Pi-block creation collapses SCCs, reconnecting incoming/outgoing edges while avoiding redundant duplicates per edge kind.
  - Simplification merges linear def-use chains when structurally safe and acyclic.
- Risks/study notes:
  - Root-node edge minimization is heuristic, not minimal.
  - Simplification only considers single outgoing def-use edges and skips immediate cycles.
  - Graph correctness depends on the underlying dependence analyzer’s conservative/confused results.
