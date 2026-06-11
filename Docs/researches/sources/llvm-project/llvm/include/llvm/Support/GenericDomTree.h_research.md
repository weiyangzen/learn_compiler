# Research: sources/llvm-project/llvm/include/llvm/Support/GenericDomTree.h

Source group: `group-006234-d5afc15a868e`
Grouped report: `Docs/researches/groups/group-006234-d5afc15a868e_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/GenericDomTree.h`
Purpose: generic dominator/post-dominator tree container and query API over graph nodes, parameterized by `NodeT` and `IsPostDom`. It owns tree nodes, roots, node-indexing, DFS numbering, incremental update entrypoints, and dominance queries.

Important symbols/configuration: `DomTreeNodeBase` stores `TheBB`, `IDom`, child/sibling links, `Level`, and cached DFS intervals. `DomTreeNodeTraits` defines how to get a node’s parent and entry block. `DominatorTreeBase` exposes `dominates`, `properlyDominates`, `findNearestCommonDominator`, `applyUpdates`, `insertEdge`, `deleteEdge`, `splitBlock`, `verify`, and `recalculate`. Storage/indexing differs based on `GraphHasNodeNumbers<NodeT *>`. Postdom trees allow multiple roots plus a virtual `nullptr` root.

Dependencies/integration: depends on `GraphTraits`, `GraphDiff`, `CFGUpdate`, allocator utilities, and `DomTreeBuilder` routines declared here and implemented in `GenericDomTreeConstruction.h`. Other analyses can use DFS intervals and tree structure for fast dominance checks.

Risks: strong assumptions that graph `NodeRef` and parent types are pointers; stale block numbering is guarded by `BlockNumberEpoch` asserts. DFS numbering is lazily maintained and can be invalid after updates. Unreachable nodes are treated specially, especially for postdoms and split/update paths.

Study notes: the header is mostly the public/stateful shell; actual construction/update algorithms live elsewhere. Focus on node storage/indexing, child-list maintenance, and the fast-vs-slow dominance query path.
