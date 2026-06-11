# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_for_ordered_messages.cpp

Source group: `group-005934-698c827da398`
Grouped report: `Docs/researches/groups/group-005934-698c827da398_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_ordered_messages.cpp`
Purpose: parser and semantic coverage for `ordered` on `target parallel for`, including required loop nest depth and constant-expression rules.

Important symbols/configuration: `tmain<T, S, N, ST>` checks template-dependent ordered counts, non-ICE expressions, duplicates, wrong types, and missing nested loops. `main` repeats the matrix for concrete types and includes a malformed recursive-looking template expression to verify parser recovery plus instantiation notes. The test is run in default, C++98, and C++11 modes.

Dependencies/integration role: pure front-end verification for both `-fopenmp` and `-fopenmp-simd`. It validates both clause parsing and later structural validation that `ordered(n)` requires `n` tightly nested loops.

Risks/study notes: this file couples `ordered` clause validation with loop-count validation, so one directive may intentionally emit multiple diagnostics. C++ mode affects some ICE/type wording, especially around pointer expressions.
