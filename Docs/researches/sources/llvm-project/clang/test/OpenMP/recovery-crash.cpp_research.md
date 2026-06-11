# Research: sources/llvm-project/clang/test/OpenMP/recovery-crash.cpp

Source group: `group-005907-21ae65c23a4b`
Grouped report: `Docs/researches/groups/group-005907-21ae65c23a4b_research.md`

## `sources/llvm-project/clang/test/OpenMP/recovery-crash.cpp`
- Purpose: crash-recovery regression test ensuring `-frecovery-ast` survives an invalid `device(undef())` expression in `target update`.
- Important coverage: single undeclared-identifier diagnostic in an OpenMP clause under recovery mode; no semantic complexity beyond parser/AST resilience.
- Integration/risk/study: protects against frontend crashes after clause-expression failure. Study only if touching error recovery in OpenMP clause parsing or target-update Sema.
