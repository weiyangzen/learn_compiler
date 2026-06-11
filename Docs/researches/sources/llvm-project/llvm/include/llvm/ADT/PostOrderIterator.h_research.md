# Research: sources/llvm-project/llvm/include/llvm/ADT/PostOrderIterator.h

Source group: `group-006153-510c2219af0a`
Grouped report: `Docs/researches/groups/group-006153-510c2219af0a_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/PostOrderIterator.h`
- Purpose: generic post-order and reverse-post-order traversal for graphs described by `GraphTraits`.
- Key pieces: `PostOrderTraversalBase` is CRTP-based and keeps traversal state in the range object, not the iterators; `DefaultSet` chooses either a numbered bitset-like visitor (`NumberSet`) or `SmallPtrSet`; helpers include `post_order`, `post_order_ext`, `inverse_post_order_ext`, and `ReversePostOrderTraversal`.
- Dependencies / role / risks: depends on `GraphTraits`, `SmallPtrSet`, `SmallVector`, and `iterator_range`; core infrastructure for CFG and graph analyses. Risks: single-use traversal state means iterator/range lifetime matters, and the file explicitly warns that piping `post_order(G)` into another lazy range can dangle because the traversal object is temporary.
