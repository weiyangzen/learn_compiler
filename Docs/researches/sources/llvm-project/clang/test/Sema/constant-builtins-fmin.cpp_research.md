# Research: sources/llvm-project/clang/test/Sema/constant-builtins-fmin.cpp

Source group: `group-006052-0bfafcec37e7`
Grouped report: `Docs/researches/groups/group-006052-0bfafcec37e7_research.md`

## `sources/llvm-project/clang/test/Sema/constant-builtins-fmin.cpp`
Purpose: constexpr validation of `__builtin_fmin*` families, mirroring the `fmax` structure for minima. It checks NaN handling, infinities, and negative-zero preservation.
Important symbols/config: same pattern as `fmax`, via `FMIN_TEST_*`. Integration role: paired coverage for minimum semantics in the constant evaluator. Risks/study notes: zero-sign expectations invert relative to `fmax`, which is easy to regress.
