# Research: sources/llvm-project/clang/test/OpenMP/taskloop_simd_collapse_messages.cpp

Source group: `group-005982-38e3558d9f95`
Grouped report: `Docs/researches/groups/group-005982-38e3558d9f95_research.md`

## `sources/llvm-project/clang/test/OpenMP/taskloop_simd_collapse_messages.cpp`
- Purpose/config: syntax/semantic diagnostics for `collapse(...)` on the combined `taskloop simd` directive.
- Important symbols/dependencies: template `tmain<T,S,N,ST>` and `main` cover missing parentheses, non-ICE arguments, dependent values, duplicates, non-positive values, and mismatch between requested collapse depth and actual number of following `for` loops.
- Integration/risk/study notes: validates both constant-expression rules and structural loop counting; study how Clang emits “as specified in 'collapse' clause” notes to connect clause parsing with later loop-nest validation.
