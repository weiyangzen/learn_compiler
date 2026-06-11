# Research: sources/llvm-project/clang/test/CodeGenCXX/array-operator-delete-call.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/array-operator-delete-call.cpp`
- Purpose: Tests that deleting arrays of trivial, nontrivial, virtual, and builtin element types calls the correct array delete runtime path.
- Key points: `COST` allocates `new S[3]`, `new V[4]`, and `new unsigned[10]`, then deletes them in the destructor; checks only pin `call void @_ZdaPv`. Study note: this is a coarse smoke test around array-delete call generation.
