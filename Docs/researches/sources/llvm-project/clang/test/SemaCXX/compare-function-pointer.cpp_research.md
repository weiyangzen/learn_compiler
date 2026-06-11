# Research: sources/llvm-project/clang/test/SemaCXX/compare-function-pointer.cpp

Source group: `group-006064-e189ba78c6a0`
Grouped report: `Docs/researches/groups/group-006064-e189ba78c6a0_research.md`

## `sources/llvm-project/clang/test/SemaCXX/compare-function-pointer.cpp`
Purpose: focused diagnostics for comparing function pointers with relational operators and `<=>`. Important symbols: `fp0_t`, `fp1_t`, externs `a`, `b`, `c`. Dependencies/config: C++20 verify test. Integration role: preserves warnings for ordered comparisons of function pointers, errors for distinct function-pointer types, and rejection of three-way comparison. Risks/study notes: small, warning-text-sensitive regression.
