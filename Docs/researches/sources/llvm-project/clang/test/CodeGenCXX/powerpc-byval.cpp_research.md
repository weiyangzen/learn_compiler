# Research: sources/llvm-project/clang/test/CodeGenCXX/powerpc-byval.cpp

Source group: `group-005792-b49292ce8be9`
Grouped report: `Docs/researches/groups/group-005792-b49292ce8be9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/powerpc-byval.cpp`
Purpose: verifies by-value passing of non-trivial C++ objects on 32-bit PowerPC lowers to plain pointer parameters in IR. Important symbols: `S` and `byval(S,S)` with assignment inside. Dependencies/integration: PowerPC Linux target only. Risks/study notes: this is about ABI lowering shape, not object semantics.
