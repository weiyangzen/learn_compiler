# Research: sources/llvm-project/clang/test/OpenMP/simd_collapse_messages.cpp

Source group: `group-005913-2f4f37691b56`
Grouped report: `Docs/researches/groups/group-005913-2f4f37691b56_research.md`

## `sources/llvm-project/clang/test/OpenMP/simd_collapse_messages.cpp`
- Purpose: negative Sema coverage for `collapse(...)` on `omp simd`, focusing on syntax recovery, integral constant-expression rules, positivity/range checks, duplicate clauses, and the requirement to provide enough nested loops.
- Important symbols/configuration: template `tmain`, `main`, and namespace `GH138493::f`; annotations pin parser failures, template-instantiation notes, and a historical crash case on invalid collapse expressions.
- Dependencies: depends on OpenMP clause parsing, constant evaluation in both C++98/C++11 modes, template substitution diagnostics, and loop-count validation after pragma parsing.
- Integration role: prevents regressions in simd-collapse semantic validation and parser crash handling.
- Risks/study notes: message text around ICE failures and “expected N for loops” is easy to destabilize; the `GH138493` case is especially valuable because it encodes a previously crashing invalid-expression path.
