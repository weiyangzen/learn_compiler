# Research: sources/llvm-project/clang/test/Profile/c-ternary.c

Source group: `group-006030-054dac8a6db5`
Grouped report: `Docs/researches/groups/group-006030-054dac8a6db5_research.md`

## `sources/llvm-project/clang/test/Profile/c-ternary.c`
Purpose: regression test for ternary expressions lowered to `select`, ensuring only the true condition evaluation increments the counter. Important symbol is `f1`; `CHECK` matches `zext` of the condition into a counter increment and then a `select`. Integration role: protects a subtle optimization/codegen path from overcounting. Risk/study note: tied to PR32019.
