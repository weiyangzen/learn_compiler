# Research: sources/llvm-project/clang/test/CodeGen/unaligned-expr.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/unaligned-expr.c`
Purpose: operational coverage for `__unaligned` loads/stores across globals, locals, pointers, arrays, typedefs, decayed params, `__alignof__`, and structs. Tests `test1`-`test23` verify emitted `align 1` where required; risk is any expression path normalizing back to natural alignment.
