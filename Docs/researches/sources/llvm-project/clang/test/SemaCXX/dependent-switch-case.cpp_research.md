# Research: sources/llvm-project/clang/test/SemaCXX/dependent-switch-case.cpp

Source group: `group-006071-97f307cbe60b`
Grouped report: `Docs/researches/groups/group-006071-97f307cbe60b_research.md`

## `sources/llvm-project/clang/test/SemaCXX/dependent-switch-case.cpp`
Purpose: parser/error-recovery regression for malformed `constexpr` code containing broken `switch`/`case` syntax. The single function intentionally produces multiple parse/semantic errors. Integration role: protects diagnostic stability, especially with the experimental constant interpreter; risk is crashy recovery paths rather than semantic correctness.
