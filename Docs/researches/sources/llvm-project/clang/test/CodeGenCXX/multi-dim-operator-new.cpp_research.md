# Research: sources/llvm-project/clang/test/CodeGenCXX/multi-dim-operator-new.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/multi-dim-operator-new.cpp`
Purpose: regression test that multi-dimensional array `new` expressions lower to array allocation calls and construct elements correctly. Key symbols are `Foo`, typedef `T = Foo (*)[3][4]`, and functions `bar`, `bug`, `test`, `pr`, `main`. Dependencies/integration: generic C++ new[] codegen with constructors. Risks/study notes: only checks that `_Znam` is used; runtime printing is incidental.
