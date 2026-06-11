# Research: sources/llvm-project/clang/lib/Tooling/FileMatchTrie.cpp

Source group: `group-005007-e7a133de192e`
Grouped report: `Docs/researches/groups/group-005007-e7a133de192e_research.md`

## `sources/llvm-project/clang/lib/Tooling/FileMatchTrie.cpp`
Implements a reverse-segment trie for matching absolute file paths against equivalent on-disk paths, including directory-symlink-aware disambiguation. Core symbols are `DefaultPathComparator`, internal `FileMatchTrieNode`, `insert`, recursive `findEquivalent`, and ambiguity reporting via the public `FileMatchTrie`. It depends on LLVM path/filesystem APIs and integrates with tooling that must canonicalize or reconcile compile-command file paths. Risks are deliberate limitations: relative paths are ignored/rejected, only directory symlinks are effectively supported, ambiguous equivalence returns empty with an error string, and trie correctness relies on the assumption that stored paths are absolute and not postfixes of one another.
