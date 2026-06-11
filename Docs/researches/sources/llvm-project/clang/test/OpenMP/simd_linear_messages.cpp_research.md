# Research: sources/llvm-project/clang/test/OpenMP/simd_linear_messages.cpp

Source group: `group-005913-2f4f37691b56`
Grouped report: `Docs/researches/groups/group-005913-2f4f37691b56_research.md`

## `sources/llvm-project/clang/test/OpenMP/simd_linear_messages.cpp`
- Purpose: semantic and syntax coverage for `linear` on `omp simd`, including old vs OpenMP 5.2 modifier syntax, step-size rules, type restrictions, threadprivate rejection, reference semantics, zero-step warnings, and clause conflicts.
- Important symbols/configuration: `xxx`, `test_linear_colons`, `test_template`, `test_warn`, `foomain`, `linear_modifiers`, and `main`; `OMP52` guards switch expected syntax from legacy `linear(val(x))` to `linear(x: val, step(...))`.
- Dependencies: depends on clause parser support for modifiers `val`/`uval`/`ref`, constant evaluation for step expressions, type checking for integral/pointer-only linear vars, and threadprivate/data-sharing analysis.
- Integration role: anchors the migration path to newer OpenMP 5.2 linear syntax while preserving legacy diagnostics and semantics.
- Risks/study notes: especially sensitive to deprecation wording and modifier parsing; the colon-ambiguity tests (`B::ib:B:bfoo()`) are useful for understanding how OpenMP clause syntax collides with C++ qualified names.
