# Research: sources/llvm-project/clang/test/Sema/builtins-x86.c

Source group: `group-006051-906907c1e9a5`
Grouped report: `Docs/researches/groups/group-006051-906907c1e9a5_research.md`

## `sources/llvm-project/clang/test/Sema/builtins-x86.c`
Purpose: x86/x86_64 semantic tests for builtin immediate ranges, invalid rounding controls, gather scale constraints, 32-bit-only builtin rejection, and constant-integer requirements. Important symbols are SSE/AVX compare builtins, `vpcom*`, `getmant*`, gather/shld/shrd builtins, and LWP builtins. Dependencies/config: `x86_64-apple-darwin`, so `readeflags_u32`/`writeeflags_u32` are deliberately unavailable. Study note: this file is mostly “immediate operand validator” coverage for a wide SIMD builtin surface.
