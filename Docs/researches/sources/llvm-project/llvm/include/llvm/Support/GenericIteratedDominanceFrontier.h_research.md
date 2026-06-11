# Research: sources/llvm-project/llvm/include/llvm/Support/GenericIteratedDominanceFrontier.h

Source group: `group-006234-d5afc15a868e`
Grouped report: `Docs/researches/groups/group-006234-d5afc15a868e_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/GenericIteratedDominanceFrontier.h`
Purpose: computes iterated dominance frontiers (IDF), optionally pruned by live-in information, for SSA phi placement or reverse-IDF use cases.

Important symbols/configuration: `IDFCalculatorBase<NodeTy, IsPostDom>` stores a dominator tree reference, defining blocks, optional live-in blocks, and a customizable `ChildrenGetterTy`. `calculate` uses a priority queue keyed by `(dom-level, DFSNumIn)` and walks dominator subtrees plus CFG edges to accumulate frontier blocks deterministically.

Dependencies/integration: relies on `DominatorTreeBase` for tree nodes, levels, DFS numbering, and node lookup; relies on `GraphTraits` children in normal or inverse direction depending on `IsPostDom`. The customization point is `IDFCalculatorDetail::ChildrenGetterTy`.

Risks: `DefBlocks` and optional `LiveInBlocks` are stored as raw pointers to external sets and must outlive the calculator. The algorithm assumes dominance tree nodes exist for defining blocks; unreachable defs are skipped. Determinism depends on valid DFS numbering.

Study notes: the key insight is that it does not build an explicit DJ-graph. Understand the role of `RootLevel` filtering and why live-in pruning happens only when a candidate frontier node is found.
