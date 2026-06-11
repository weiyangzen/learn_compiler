# Research: sources/llvm-project/clang/test/Sema/warn-char-subscripts.cpp

Source group: `group-006058-08d13b801705`
Grouped report: `Docs/researches/groups/group-006058-08d13b801705_research.md`

## `sources/llvm-project/clang/test/Sema/warn-char-subscripts.cpp`
- Purpose: C++ version of `-Wchar-subscripts`, capturing constant-expression differences from C.
- Important symbols: same `t1`..`t16` structure as the C file, but `const char` and `constexpr char` positive values are treated as known-safe in some cases.
- Dependencies/integration: `-verify` only; exercises C++ constant-evaluation effects on warning suppression.
- Risks/study notes: contrast `t13`/`t14` with the C file to see where C++ constant expressions suppress the type warning.
