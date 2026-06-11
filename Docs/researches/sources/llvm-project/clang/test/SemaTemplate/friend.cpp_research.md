# Research: sources/llvm-project/clang/test/SemaTemplate/friend.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/friend.cpp`
Purpose: tests non-template friend semantics, qualified friend matching, inline namespace interactions, and instantiation-time diagnostics for invalid friend redeclarations. Key symbols are `A<T>::B`, `qualified_friend::*`, `qualified_friend_finds_nothing`, `PR37556`, and `GH61851`; integration is friend lookup and redeclaration matching, with risk in qualified lookup against existing namespace/class members.
