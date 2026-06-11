# Research: sources/llvm-project/clang/test/CodeGenCXX/array-default-argument.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/array-default-argument.cpp`
- Purpose: Verifies per-element default-argument temporary construction/destruction when building arrays of class type, including EH cleanup.
- Key points: `B b[5];` requires constructing a fresh temporary `A` for each `B(A = A())`; checks cover the loop, destruction of the temporary after each element, and cleanup of partially constructed arrays on exceptions. Risks/study notes: the subtlety is lifetime of the default-argument temporary, not array storage itself.
