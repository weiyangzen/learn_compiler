# Research: sources/llvm-project/clang/test/CodeGen/overloadable.c

Source group: `group-005772-78372921834f`
Grouped report: `Docs/researches/groups/group-005772-78372921834f_research.md`

## `sources/llvm-project/clang/test/CodeGen/overloadable.c`
Purpose: tests C `__attribute__((overloadable))` mangling, overload selection, and taking addresses of overloaded functions.  
Important symbols/configuration: many overloads of `f`, address-of tests with `addrof_many` / `addrof_single`, and pointer-conversion ambiguity cases `ovl_bar`, `ovl_baz`, `ovl_baz2`.  
Dependencies/integration: overload resolution, Itanium mangling, `enable_if` filtering, and function-pointer conversion ranking.  
Risks/study notes: good study file for C-overloadable semantics, especially when selecting an overload by target pointer type.
