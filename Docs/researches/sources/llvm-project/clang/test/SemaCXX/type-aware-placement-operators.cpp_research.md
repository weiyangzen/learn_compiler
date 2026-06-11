# Research: sources/llvm-project/clang/test/SemaCXX/type-aware-placement-operators.cpp

Source group: `group-006077-94f2e26d315d`
Grouped report: `Docs/researches/groups/group-006077-94f2e26d315d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/type-aware-placement-operators.cpp`
Purpose: tests placement forms of typed allocators and matching placement deletes. Important symbols: `Context`, classes `S1`..`S4`, deleted typed placement deletes `#1`..`#5`, and both explicit placement arguments and explicit alignment arguments. Dependencies/integration: C++26 typed allocators with exceptions enabled so constructor-cleanup delete paths matter. Risks/study notes: the crucial rule is that typed placement `operator new` needs a matching typed placement `operator delete` in the same scope; ordinary typed delete is not enough.
