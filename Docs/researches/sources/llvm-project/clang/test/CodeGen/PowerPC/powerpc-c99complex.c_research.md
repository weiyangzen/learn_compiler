# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/powerpc-c99complex.c

Source group: `group-005174-7b5d3f01ecf3`
Grouped report: `Docs/researches/groups/group-005174-7b5d3f01ecf3_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/powerpc-c99complex.c`
This file checks ABI lowering for `_Complex float`, `_Complex double`, and `_Complex long double` across AIX, PPC64 Linux, PPC64LE Linux, and 32-bit PPC Linux. `foo1`/`foo2`/`foo3` show when complex values are returned directly as `{T,T}` and when 32-bit Linux uses `sret`/`byval`; `foo3` also distinguishes non-128-bit versus `ppc_fp128` long double. It is ABI-focused, so the main risk is silent target-specific calling-convention drift.
