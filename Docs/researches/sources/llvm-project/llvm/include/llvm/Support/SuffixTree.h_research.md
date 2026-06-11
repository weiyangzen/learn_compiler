# Research: sources/llvm-project/llvm/include/llvm/Support/SuffixTree.h

Source group: `group-006237-26f7f8304494`
Grouped report: `Docs/researches/groups/group-006237-26f7f8304494_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/SuffixTree.h`
Purpose: declares LLVM’s suffix tree over `ArrayRef<unsigned>` using Ukkonen’s linear-time construction. Key symbols are `SuffixTree`, `RepeatedSubstring`, internal `ActiveState`, allocation helpers `insertLeaf/insertInternalNode/insertRoot`, construction helpers `extend/setSuffixIndices/setLeafNodes`, and `RepeatedSubstringIterator`. Dependencies include `SuffixTreeNode.h`, `ArrayRef`, and bump allocators specialized for internal and leaf nodes. Integration role: reusable substring/repetition analysis, explicitly mentioning Machine Outliner behavior via `OutlinerLeafDescendants`. Risks/study notes: tree operates on integer sequences, not text; iterator semantics depend on post-order leaf numbering and a minimum repeated length of 2; correctness and performance hinge on source implementation of Ukkonen details not shown here.
