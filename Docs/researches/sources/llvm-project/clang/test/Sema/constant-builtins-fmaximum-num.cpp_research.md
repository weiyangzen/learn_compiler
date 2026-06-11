# Research: sources/llvm-project/clang/test/Sema/constant-builtins-fmaximum-num.cpp

Source group: `group-006052-0bfafcec37e7`
Grouped report: `Docs/researches/groups/group-006052-0bfafcec37e7_research.md`

## `sources/llvm-project/clang/test/Sema/constant-builtins-fmaximum-num.cpp`
Purpose: constexpr test for `__builtin_fmaximum_num*`, including both quiet NaN and signaling NaN handling. It additionally checks that signaling NaNs are quieted in the result.
Important symbols/config: `NaN`, `SNaN`, `Inf`, `NegInf`; macro suite `FMAXIMUMNUM_TEST_*`. Integration role: differentiates `fmaximum_num` semantics from plain `fmax`, especially around signaling NaNs. Risks/study notes: study the `__builtin_issignaling` assertions; they are the ABI/semantic discriminator here.
