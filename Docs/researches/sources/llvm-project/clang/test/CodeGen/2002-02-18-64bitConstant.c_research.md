# Research: sources/llvm-project/clang/test/CodeGen/2002-02-18-64bitConstant.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2002-02-18-64bitConstant.c`
Purpose: regression for 64-bit integer literal handling. Key code is `long long Var = 123455678902ll; printf("%lld\n", Var);`; integration is compile-only; study note is literal parsing/storage width correctness.
