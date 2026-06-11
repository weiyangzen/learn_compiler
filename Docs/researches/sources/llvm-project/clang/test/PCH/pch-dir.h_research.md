# Research: sources/llvm-project/clang/test/PCH/pch-dir.h

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/pch-dir.h`
Minimal language-sensitive header declaring `i` in C++ and `j` in C. It is used solely to distinguish C and C++ `.gch` variants in the companion directory-probing test. Study note: the small surface keeps the selection logic under test, not semantic complexity.
