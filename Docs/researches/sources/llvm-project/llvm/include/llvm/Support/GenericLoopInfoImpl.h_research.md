# Research: sources/llvm-project/llvm/include/llvm/Support/GenericLoopInfoImpl.h

Source group: `group-006234-d5afc15a868e`
Grouped report: `Docs/researches/groups/group-006234-d5afc15a868e_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/GenericLoopInfoImpl.h`
Purpose: out-of-line/template implementation for loop queries, verification, and stable loop discovery/population.

Important symbols/configuration: implements exit/preheader/latch helpers, `addBasicBlockToLoop`, `replaceChildLoopWith`, `verifyLoop`, and printing. Loop discovery uses `discoverAndMapSubloop`, then `PopulateLoopsDFS` to populate block/subloop vectors in stable order. `LoopInfoBase::analyze` performs a dominator-tree postorder walk, finds backedges via domination, builds loops, then does a forward CFG traversal to finalize ordering.

Dependencies/integration: consumes `DomTreeBase<BlockT>` and graph traversal utilities (`post_order`, `inverse_children`, `depth_first`). Verification recomputes a fresh `LoopInfoBase` and compares loop structure recursively.

Risks: correctness depends on dominance-based identification of headers/backedges; irreducible SCCs remain outside this model. Verification is debug-heavy and can be expensive. Stable ordering logic is subtle: top-level loops are stored reverse program order, then different getters re-order as needed.

Study notes: the two-phase algorithm matters: reverse traversal maps membership cheaply, forward DFS establishes deterministic block/subloop order. This file explains how LLVM keeps loop forests stable across predecessor order differences.
