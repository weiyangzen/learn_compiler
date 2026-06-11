# Research: sources/llvm-project/llvm/include/llvm/CGData/OutlinedHashTree.h

Source group: `group-006168-ec7fd2703b6a`
Grouped report: `Docs/researches/groups/group-006168-ec7fd2703b6a_research.md`

## `sources/llvm-project/llvm/include/llvm/CGData/OutlinedHashTree.h`
- Purpose: trie-like structure tracking sequences of stable instruction hashes that were outlined across modules.
- Important symbols: `HashNode` (`Hash`, optional `Terminals`, `Successors`); `OutlinedHashTree` APIs `walkGraph`, `clear`, `empty`, `size`, `depth`, `insert`, `merge`, `find`.
- Dependencies/integration: uses `stable_hash`, YAML-supporting includes, and unordered successor maps; represents one major payload kind in codegen-data.
- Risks/study notes: root is a special zero-hash/non-terminal node; successor container uses `unordered_map` because `stable_hash` may take DenseMap tombstone values; traversal can be sorted or unsorted depending on serialization/debug needs.
