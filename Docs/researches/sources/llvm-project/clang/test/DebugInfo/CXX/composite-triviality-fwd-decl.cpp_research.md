# Research: sources/llvm-project/clang/test/DebugInfo/CXX/composite-triviality-fwd-decl.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/composite-triviality-fwd-decl.cpp`
Purpose: verifies whether forward-declared composite types get `DIFlagNonTrivial` differs between C and C++. Key symbol is incomplete `struct Incomplete` referenced through a function pointer. Integration is language-mode-sensitive type-triviality tagging.
