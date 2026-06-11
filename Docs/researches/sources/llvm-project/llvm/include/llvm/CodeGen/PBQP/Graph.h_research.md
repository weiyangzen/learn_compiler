# Research: sources/llvm-project/llvm/include/llvm/CodeGen/PBQP/Graph.h

Source group: `group-006177-07a027578930`
Grouped report: `Docs/researches/groups/group-006177-07a027578930_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/PBQP/Graph.h`
- Purpose: templated PBQP problem graph supporting nodes, edges, cost storage, adjacency, and solver callbacks.
- Important symbols: `GraphBase` ids; `Graph<SolverT>` with nested `NodeEntry`, `EdgeEntry`, iterators/ID sets; graph metadata and cost allocator integration; mutators like `addNode`, `addEdge`, `setNodeCosts`, `updateEdgeCosts`, `disconnectEdge`, `reconnectEdge`, `removeNode`, `removeEdge`.
- Dependencies: solver type must define cost/metadata types and callback hooks; uses STL vectors plus `llvm::is_contained`.
- Integration role: core mutable PBQP IR used by register-allocation PBQP solvers and reduction rules.
- Risks: header-visible API is low-level and mutation-heavy; adjacency bookkeeping uses swap-pop indices and solver callbacks, so consistency is easy to break; visible snippet appears to reference methods like `adjEdgesBegin`, `disconnect()`, and `invalidate()` not shown elsewhere in the header, so this file should be read carefully with implementation/build context.
- Study notes: mentally separate three concerns: pooled cost ownership, sparse-id storage with free lists, and solver-notification hooks.
