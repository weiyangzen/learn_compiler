# Research: sources/llvm-project/clang/test/Sema/PowerPC/builtins-bcd-format-conversion.c

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/PowerPC/builtins-bcd-format-conversion.c`
Purpose: checks argument typing and immediate validation for Power9 BCD builtins. Important builtins are `__builtin_ppc_bcdsetsign`, `bcdshift`, `bcdshiftround`, and `bcdtruncate`, driven by `DECL_COMMON_VARS`. Role: sema-only coverage that first argument must be `vector unsigned char`, other control args must be integer constants in range.
