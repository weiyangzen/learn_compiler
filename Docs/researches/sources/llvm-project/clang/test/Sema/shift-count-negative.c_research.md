# Research: sources/llvm-project/clang/test/Sema/shift-count-negative.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/shift-count-negative.c`
Constant-expression diagnostics for negative shift counts in enum initializers, across C and C++. C permits GNU folding with a warning; C++ rejects non-constant expressions and notes the negative count. This file isolates constexpr-vs-extension behavior.
