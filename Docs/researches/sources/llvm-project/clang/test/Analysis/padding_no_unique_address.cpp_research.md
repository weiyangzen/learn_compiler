# Research: sources/llvm-project/clang/test/Analysis/padding_no_unique_address.cpp

Source group: `group-005043-00b9b1edf079`
Grouped report: `Docs/researches/groups/group-005043-00b9b1edf079_research.md`

## `sources/llvm-project/clang/test/Analysis/padding_no_unique_address.cpp`
Purpose: regression for padding analysis in the presence of `[[no_unique_address]]` empty members. Important symbols are empty `class Empty` and small structs that differ only in whether padding should still be reported; integration role is ensuring the checker respects storage-elision-like semantics while still finding real padding.
