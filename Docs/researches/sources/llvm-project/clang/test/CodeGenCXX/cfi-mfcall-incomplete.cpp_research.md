# Research: sources/llvm-project/clang/test/CodeGenCXX/cfi-mfcall-incomplete.cpp

Source group: `group-005782-3e53439eb61b`
Grouped report: `Docs/researches/groups/group-005782-3e53439eb61b_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cfi-mfcall-incomplete.cpp`
- Purpose: tests CFI member-function-call checks when the class type is incomplete.
- Key pieces: forward declaration `struct S;` and `f(S*, void (S::*)())`.
- Integration / risks / study notes: confirms only the member-function-pointer type test is emitted, not object-type checks requiring a full class definition.
