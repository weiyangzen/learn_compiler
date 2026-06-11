# Research: sources/llvm-project/llvm/include/llvm/ADT/DepthFirstIterator.h

Source group: `group-006151-a201c39401f3`
Grouped report: `Docs/researches/groups/group-006151-a201c39401f3_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/DepthFirstIterator.h`
Purpose: generic DFS and inverse-DFS iterators over `GraphTraits` graphs, with optional externally supplied visited storage. Important symbols are `df_iterator_storage`, `df_iterator_default_set`, `df_iterator`, `df_ext_iterator`, `idf_iterator`, `skipChildren()`, `getPathLength/getPath`, and the range helpers `depth_first`, `inverse_depth_first`, and external-storage variants; it depends on `GraphTraits`, `SmallPtrSet`, `iterator_range`, and `optional`. Risks/study notes: external-storage iterators are input iterators rather than forward iterators, equality is stack-state equality, traversal is lazy with child iterators stored in `optional`, and `completed(NodeRef)` is a quiet extension point for distinguishing DFS edge classes.
