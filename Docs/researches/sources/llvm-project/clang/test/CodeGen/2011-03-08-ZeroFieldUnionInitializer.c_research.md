# Research: sources/llvm-project/clang/test/CodeGen/2011-03-08-ZeroFieldUnionInitializer.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2011-03-08-ZeroFieldUnionInitializer.c`
Purpose: compile-only regression for const initializer through anonymous packed empty struct inside a union. Important symbol is `const fenv_t _FE_DFL_ENV = {{{ 0, 0, 0, 0 }}};`; integration is zero-sized anonymous member init robustness.
