# Research: sources/llvm-project/clang/include/clang/Tooling/FileMatchTrie.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/FileMatchTrie.h`
- Trie-based matcher for mapping an arbitrary file path to an equivalent entry in a compilation database despite symlinks and differing path prefixes.
- Uses a pluggable `PathComparator` and searches by longest matching suffix, then verifies equivalence; ambiguity and no-match cases both return empty results, with errors only for ambiguity.
- Study note: correctness depends on comparator behavior, not just string trie structure.
