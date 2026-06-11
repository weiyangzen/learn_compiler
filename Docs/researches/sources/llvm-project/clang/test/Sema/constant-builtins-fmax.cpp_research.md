# Research: sources/llvm-project/clang/test/Sema/constant-builtins-fmax.cpp

Source group: `group-006052-0bfafcec37e7`
Grouped report: `Docs/researches/groups/group-006052-0bfafcec37e7_research.md`

## `sources/llvm-project/clang/test/Sema/constant-builtins-fmax.cpp`
Purpose: constexpr validation of `__builtin_fmax*` families across NaN, infinities, zeros, and multiple FP types. It runs with both evaluators in C++17.
Important symbols/config: `NaN`, `Inf`, `NegInf` and macro suite `FMAX_TEST_*`; instantiations cover `double`, `float`, `long double`, `__fp16`, and optional `__float128`. Integration role: pins constant-folded IEEE-ish behavior for max builtins, including sign of zero. Risks/study notes: the zero-sign tests are the subtle part; they distinguish correct tie-breaking from “just compare numerically”.
