# Research: sources/llvm-project/clang/test/CodeGen/struct-passing.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/struct-passing.c`
Purpose: tests ABI lowering and memory-effect attributes for by-value structs returned, passed, and used in varargs. `f0`–`f9` declarations cover `const`/`pure` plus sret/byval cases; `ps[]` retains those types; `test` verifies callsite attrs for varargs with `T1` versus pointer arguments. Risk is divergence between function attrs and callsite memory effects or incorrect vararg byval lowering.
