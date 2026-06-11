# Research: sources/llvm-project/llvm/include/llvm/ADT/SCCIterator.h

Source group: `group-006153-510c2219af0a`
Grouped report: `Docs/researches/groups/group-006153-510c2219af0a_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/SCCIterator.h`
- Purpose: strongly connected component traversal using Tarjan DFS, yielding SCCs in reverse topological order of the SCC DAG.
- Key pieces: `scc_iterator` keeps `nodeVisitNumbers`, `SCCNodeStack`, and a non-recursive DFS `VisitStack`; `GetNextSCC()` pops one complete SCC at a time, `hasCycle()` treats multi-node SCCs or self-loops as cyclic, and `ReplaceNode()` updates the visitation map after graph mutation.
- Dependencies / role / risks: depends on `GraphTraits`, `DenseMap`, `DenseSet`, iterator facade, and many standard containers; it is standard graph-analysis infrastructure. Risks: traversal is single-pass forward-only, equality compares full internal state, and the separate `scc_member_iterator` assumes a much richer graph model (`Node->Edges` with `Source`, `Target`, `Weight`) to produce a hot-edge-biased member order via maximum spanning tree plus Kahn traversal.
