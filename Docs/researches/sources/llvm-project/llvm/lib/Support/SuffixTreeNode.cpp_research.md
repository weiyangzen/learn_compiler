# Research: sources/llvm-project/llvm/lib/Support/SuffixTreeNode.cpp

Source group: `group-006389-6ea5993a0c73`
Grouped report: `Docs/researches/groups/group-006389-6ea5993a0c73_research.md`

## `sources/llvm-project/llvm/lib/Support/SuffixTreeNode.cpp`
- Defines simple accessors/mutators for suffix-tree node metadata: substring bounds, concatenated length, suffix links, suffix indices, and descendant leaf index ranges.
- `SuffixTreeInternalNode::isRoot()` is encoded as `StartIdx == EmptyIdx`; leaf end positions come from an external pointer, matching the shared-leaf-end update model used during construction.
- Risks/study notes: most misuse is guarded only by asserts (`setLink`, `getEndIdx`), so release builds assume callers maintain those invariants.
