# Research: sources/llvm-project/clang/test/Sema/PowerPC/ppc-bool.c

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/PowerPC/ppc-bool.c`
Purpose: tiny regression for integer promotion of `_Bool` under unary `+` on old PPC Darwin. Important symbols are the two declarations of `should_be_int`. Role: protects a target-sensitive promoted-type rule.
