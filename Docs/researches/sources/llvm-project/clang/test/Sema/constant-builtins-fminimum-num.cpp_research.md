# Research: sources/llvm-project/clang/test/Sema/constant-builtins-fminimum-num.cpp

Source group: `group-006052-0bfafcec37e7`
Grouped report: `Docs/researches/groups/group-006052-0bfafcec37e7_research.md`

## `sources/llvm-project/clang/test/Sema/constant-builtins-fminimum-num.cpp`
Purpose: constexpr validation of `__builtin_fminimum_num*`, including quieting behavior for signaling NaNs. This is the minimum-side counterpart to `fmaximum_num`.
Important symbols/config: macro suite `FMINIMUMNUM_TEST_*` with `NaN`, `SNaN`, `Inf`, `NegInf`. Integration role: locks in the newer IEEE-style “minimum number” builtin semantics. Risks/study notes: signaling-NaN cases are the main differentiator from `fmin`.
