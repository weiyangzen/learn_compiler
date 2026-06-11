# Research: sources/llvm-project/clang/test/CodeGenCXX/global-llvm-constant.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/global-llvm-constant.cpp`
- Purpose: distinguishes globals that can be emitted as LLVM `constant` from those that must remain mutable globals despite `const` at the C++ level.
- Important symbols/config: `const A x` is non-constant due to constructor; `const X x2 = {&add}` is a true constant; `const X2 x2b` is mutable at IR level because of `mutable` member in subobject.
- Dependencies/integration: Itanium ABI triple, emitted global definitions only.
- Risks/study notes: good study case for C++ constness vs LLVM immutability; regressions affect optimization opportunities and correctness.
