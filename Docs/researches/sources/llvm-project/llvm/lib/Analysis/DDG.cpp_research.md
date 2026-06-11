# Research: sources/llvm-project/llvm/lib/Analysis/DDG.cpp

Source group: `group-006251-19bdb27b50c9`
Grouped report: `Docs/researches/groups/group-006251-19bdb27b50c9_research.md`

## `sources/llvm-project/llvm/lib/Analysis/DDG.cpp`
- Purpose: implementation of the data dependence graph (DDG), including node/edge classes, graph construction, node simplification, pi-block formation hooks, and loop-level analysis entry points.
- Important symbols/configuration: hidden flags `-ddg-simplify` and `-ddg-pi-blocks` control graph postprocessing. `DDGNode` supports instruction collection across simple nodes and pi-blocks. `SimpleDDGNode` stores one or more consecutive instructions; `PiBlockDDGNode` groups SCC-like cyclic regions. `DataDependenceGraph` owns nodes/edges and maps member nodes to their enclosing pi-block. `DDGBuilder::areNodesMergeable` and `mergeNodes` implement simplification by folding adjacent simple nodes in the same basic block.
- Dependencies: built on generic directed-graph templates, `DependenceInfo`, SCC iteration, loop traversal, and `LoopBlocksDFS`.
- Integration role: provides a dependence graph view for loop analyses/transformations, especially consumers needing memory/register dependency structure and cycle grouping.
- Risks: ownership is manual (`delete` for edges/nodes), so graph mutation invariants matter. Root-node timing is constrained: new nodes generally cannot be added after root linking except pi-blocks. Simplification intentionally merges only same-BB simple nodes, so graph shape depends on hidden flags and builder policy.
- Study notes: separate three layers: node/edge data structures, `DataDependenceGraph` ownership/printing, and `DDGBuilder` policy hooks. Pi-block semantics are important: member nodes remain in the graph but are hidden from some views.
