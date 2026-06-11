# Research: sources/llvm-project/clang/test/Sema/attr-sentinel.c

Source group: `group-006049-6f7c267cfa1e`
Grouped report: `Docs/researches/groups/group-006049-6f7c267cfa1e_research.md`

## `sources/llvm-project/clang/test/Sema/attr-sentinel.c`
Purpose: call-site diagnostic coverage for `__sentinel__` on variadic functions and function pointers. Important symbols are `foo1`, `foo5`, `foo6`, `foo7`, pointer vars `b/z/y`, and macro `FOOMACRO`; risk is off-by-one interpretation of sentinel position and macro-expanded call handling.
