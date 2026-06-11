# Research: sources/llvm-project/clang/test/CodeGen/target-builtin-error-2.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/target-builtin-error-2.c`
Purpose: proves runtime feature checks do not make feature-gated builtins legal in the current function. In `wombat`, the `if (__builtin_cpu_supports("avx"))` branch still may not call `__builtin_ia32_vpermilvarps` unless the function itself has AVX enabled. Risk is conflating runtime dispatch with compile-time subtarget requirements.
