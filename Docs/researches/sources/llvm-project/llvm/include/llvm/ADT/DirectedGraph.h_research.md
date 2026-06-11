# Research: sources/llvm-project/llvm/include/llvm/ADT/DirectedGraph.h

Source group: `group-006151-a201c39401f3`
Grouped report: `Docs/researches/groups/group-006151-a201c39401f3_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/DirectedGraph.h`
Purpose: CRTP-style building blocks for explicit directed graphs: `DGEdge`, `DGNode`, and `DirectedGraph`. Important APIs are edge/node equality via derived `isEqualTo`, node edge storage in `SetVector<EdgeType*>`, graph node storage in `SmallVector<NodeType*>`, `connect`, `removeNode`, `findIncomingEdgesToNode`, and `findEdgesTo`; it depends on `GraphTraits`, `SetVector`, `SmallVector`, and debug/raw output headers, though this header itself does not define GraphTraits specializations. Risks/study notes: ownership/lifetime of nodes and edges is external, default equality is address-based, multiple edges to the same target are allowed, and `findIncomingEdgesToNode` reuses a temporary vector per node scan.
