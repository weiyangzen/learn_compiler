# Research: sources/llvm-project/clang/test/CodeGen/gcc_struct-msvc-todo-2.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/gcc_struct-msvc-todo-2.c`
Purpose: same unsupported-layout diagnostic, but via `-fms-layout-compatibility=itanium` instead of explicit `gcc_struct`. Symbol `t1` again triggers the expected error. Dependencies are MSVC triple plus the compatibility option. This pairs with the previous file to cover both source-driven and flag-driven entry points into the unsupported mode.
