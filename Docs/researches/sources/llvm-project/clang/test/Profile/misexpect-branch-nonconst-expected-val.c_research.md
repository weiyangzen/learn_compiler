# Research: sources/llvm-project/clang/test/Profile/misexpect-branch-nonconst-expected-val.c

Source group: `group-006030-054dac8a6db5`
Grouped report: `Docs/researches/groups/group-006030-054dac8a6db5_research.md`

## `sources/llvm-project/clang/test/Profile/misexpect-branch-nonconst-expected-val.c`
Purpose: ensures misexpect does not warn when the expected value passed to `__builtin_expect` is non-constant. Important symbol is `bar` using `buzz()` as the second operand to `__builtin_expect`. Integration role: diagnostic gating test. Study note: “no diagnostics” here is about analyzability, not runtime likelihood.
