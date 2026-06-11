# Research: sources/llvm-project/llvm/lib/ProfileData/MemProfRadixTree.cpp

Source group: `group-006376-db7345d10460`
Grouped report: `Docs/researches/groups/group-006376-db7345d10460_research.md`

## `sources/llvm-project/llvm/lib/ProfileData/MemProfRadixTree.cpp`
- Purpose: compresses MemProf call stacks into a radix-array encoding with shared prefixes and reversible linear call-stack IDs.
- Important symbols/configuration: `CallStackRadixTreeBuilder::encodeCallStack`, `build`, `RadixArray`, `CallStackPos`, `Indexes`, and `computeFrameHistogram`.
- Dependencies/integration/risks/study notes: depends on `MapVector`, frame-index maps, and MemProf linear ID types; risks are the intentionally non-obvious negative-parent-offset encoding, reverse-order build/reverse pass, and strict reliance on leaf-to-root vs root-to-leaf conventions; study with a tiny worked example before reading `build`.
