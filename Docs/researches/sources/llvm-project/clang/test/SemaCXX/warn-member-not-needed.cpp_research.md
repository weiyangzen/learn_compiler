# Research: sources/llvm-project/clang/test/SemaCXX/warn-member-not-needed.cpp

Source group: `group-006082-5406baa9b008`
Grouped report: `Docs/researches/groups/group-006082-5406baa9b008_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-member-not-needed.cpp`
Purpose: class-member analogue of “function not needed,” under `-Wunneeded-member-function`. It covers ordinary private members, member template specializations, and one explicit instantiation that should count as used; study note is that all diagnostics are in an anonymous namespace, so linkage/internalization assumptions matter.
