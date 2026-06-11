# Research: sources/llvm-project/llvm/lib/Support/SuffixTree.cpp

Source group: `group-006389-6ea5993a0c73`
Grouped report: `Docs/researches/groups/group-006389-6ea5993a0c73_research.md`

## `sources/llvm-project/llvm/lib/Support/SuffixTree.cpp`
- Builds a suffix tree over `ArrayRef<unsigned>` using an incremental Ukkonen-style algorithm, then optionally records descendant-leaf ranges for outlining use cases.
- Important symbols are `insertLeaf`, `insertInternalNode`, `setSuffixIndices`, `setLeafNodes`, `extend`, and `RepeatedSubstringIterator::advance`; node storage uses dedicated allocators for leaves and internals.
- Risks/study notes: this implementation is index-heavy and invariant-sensitive, especially around `Active`, `LeafEndIdx`, and suffix links; repeated-substring iteration is structural and only reports nodes with at least two leaf descendants.
