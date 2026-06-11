# Research: sources/llvm-project/clang/test/CodeGenCXX/ms-union-member-ref.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ms-union-member-ref.cpp`
Purpose: verifies reference members inside a union are accessed as an extra load of the stored pointer-to-object. Key symbols are union `A { int*& ref; int** ptr; }` and functions `f1/f2/f3`. Dependencies/integration: Win32 MS extensions and union/reference lowering. Risks/study notes: good tiny example that a reference-typed union field is represented via pointer indirection in IR.
