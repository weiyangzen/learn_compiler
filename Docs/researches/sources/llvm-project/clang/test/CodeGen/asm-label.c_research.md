# Research: sources/llvm-project/clang/test/CodeGen/asm-label.c

Source group: `group-005751-d81bd8b0a1a9`
Grouped report: `Docs/researches/groups/group-005751-d81bd8b0a1a9_research.md`

## `sources/llvm-project/clang/test/CodeGen/asm-label.c`
Purpose: tests asm labels on functions, globals, static locals, libc aliases, and interaction with builtins. Important symbols are `strerror`/`alias`, global `x`/`foo`, static `y`/`bar`, `memcpy`/`__GI_memcpy`, `lrint`, `abs`, and `sin`. Integration role is symbol naming/mangling in IR declarations and calls; study note is the explicit FIXME showing builtins like `__builtin_sin` are not redirected through asm labels.
