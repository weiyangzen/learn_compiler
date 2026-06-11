# Research: sources/llvm-project/clang/test/OpenMP/distribute_simd_dist_schedule_messages.cpp

Source group: `group-005864-e498ae532416`
Grouped report: `Docs/researches/groups/group-005864-e498ae532416_research.md`

## `sources/llvm-project/clang/test/OpenMP/distribute_simd_dist_schedule_messages.cpp`
- Purpose: negative `clang -verify` coverage for `dist_schedule` on `#pragma omp distribute simd`, under both `-fopenmp` and `-fopenmp-simd`.
- Important symbols/configuration: `foo()`, `foobool(int)`, forward-declared `S1`, template `tmain<T, N>`, and `main`. Runs use an explicit macOS triple and `-ferror-limit 100` to keep all diagnostics visible.
- Dependencies: OpenMP clause parsing/semantic analysis, `-verify` comments, and expression type checking for the optional chunk argument.
- Integration role: validates the required `dist_schedule(static[, chunk])` form, rejects missing `(`, missing `static`, missing chunk expressions, duplicate `dist_schedule` clauses, non-value names (`S1`), bad assignment expressions, and non-integral chunk expressions such as `char *`.
- Risks: mostly parser-diagnostic brittle; because the clause grammar is narrow, small frontend wording changes can invalidate many expectations at once.
- Study notes: unlike `collapse`, this file is mostly about clause-shape enforcement. The meaningful semantic branch is the chunk expression type check and duplicate-clause rejection.
