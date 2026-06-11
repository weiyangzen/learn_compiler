# Research: sources/llvm-project/clang/test/CodeGenCXX/noinline-template.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/noinline-template.cpp`
Purpose: regression test that `noinline` on an out-of-line template member definition survives instantiation. Key symbols are `Vector<T>::growStorageBy` and `foo()`. Dependencies/integration: template instantiation plus function attribute propagation. Risks/study notes: tiny but valuable for attribute-dropping bugs.
