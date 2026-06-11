# Research: sources/llvm-project/clang/test/Modules/structural-equivalent-recursive-types.c

Source group: `group-005840-918161e66a14`
Grouped report: `Docs/researches/groups/group-005840-918161e66a14_research.md`

## `sources/llvm-project/clang/test/Modules/structural-equivalent-recursive-types.c`
Purpose: no-diagnostics regression for structurally equivalent recursive C types imported from separate modules. Important visible use is `struct some_descriptor *st` and `st->thunk`. Integration role is recursive-type equivalence across modular headers.
