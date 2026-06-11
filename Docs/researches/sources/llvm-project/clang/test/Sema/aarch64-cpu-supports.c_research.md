# Research: sources/llvm-project/clang/test/Sema/aarch64-cpu-supports.c

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-cpu-supports.c`
Purpose: checks AArch64 `__builtin_cpu_supports` requires a string literal and valid feature grammar. Important cases are non-literal `ssbs2`, invalid strings like `""`, `"pmull128"`, `"sve2,sve"`, `"default"`, and a whitespace-heavy valid example `" ssbs + bti "`. Role: frontend parser for feature-query strings.
