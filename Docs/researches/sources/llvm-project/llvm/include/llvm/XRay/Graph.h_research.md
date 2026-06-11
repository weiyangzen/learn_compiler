# Research: sources/llvm-project/llvm/include/llvm/XRay/Graph.h

Source group: `group-006249-48c7769b0371`
Grouped report: `Docs/researches/groups/group-006249-48c7769b0371_research.md`

## `sources/llvm-project/llvm/include/llvm/XRay/Graph.h`
Template `llvm::xray::Graph<VertexAttribute, EdgeAttribute, VI>` is a directed graph container for XRay call-graph/statistics use cases, backed by `DenseMap` for vertices/edges and `DenseSet` adjacency indexes for in/out neighbors. Important symbols are `VertexIdentifier`, `EdgeIdentifier`, iterator/view types (`VertexView`, `EdgeView`, `InOutEdgeView`), and `operator[]`/`at()`/`insert()` APIs; edge insertion eagerly materializes endpoint vertices and neighbor indexes. It depends on LLVM ADTs plus `Expected`/`StringError` for checked lookup failures, and integrates as a generic in-memory graph primitive rather than a serialized format. Risks/study notes: mutating via `operator[]` has side effects on vertex/neighborhood state, there is no erase API or invariant repair path, neighbor iterators dereference through `Edges.find(...)` and therefore assume adjacency maps stay synchronized with `Edges`.
