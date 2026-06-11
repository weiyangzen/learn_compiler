# Research: sources/llvm-project/clang/test/Analysis/clang-suppress/friends.cpp

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/clang-suppress/friends.cpp`
Regression matrix for `[[clang::suppress]]` on friend functions, friend templates, explicit specializations, friend classes, and edge cases. Key symbols are the `A1`-`E8` cases plus `TypeA/TypeB/Specialized`; the test depends on `core,debug.ExprInspection` and verifies that suppression follows the lexical owner of inline friend bodies but not out-of-line definitions or external explicit specializations. Study note: ADL and instantiation visibility are part of the contract, especially `E6` where class-template instantiation is required before the friend becomes callable.
