# Research: sources/llvm-project/llvm/include/llvm/Support/SuffixTreeNode.h

Source group: `group-006237-26f7f8304494`
Grouped report: `Docs/researches/groups/group-006237-26f7f8304494_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/SuffixTreeNode.h`
Purpose: node model for `SuffixTree`, separating shared substring metadata from internal/leaf specifics. Important symbols are base `SuffixTreeNode`, `SuffixTreeInternalNode`, and `SuffixTreeLeafNode`; fields include `StartIdx`, `ConcatLen`, leaf-range indices, internal-node `EndIdx`, suffix `Link`, `Children`, and leaf-node `SuffixIdx` plus shared `EndIdx` pointer. Dependencies are `DenseMap` and LLVM RTTI-style `classof` patterns. Integration role: ABI-visible layout for suffix tree construction and repeated-substring traversal. Risks/study notes: `EmptyIdx = -1` relies on unsigned wraparound sentinel semantics; comments note internal/leaf end-index update strategy via shared pointers/values to avoid O(N) updates; leaf-range bookkeeping is essential for substring occurrence extraction.
