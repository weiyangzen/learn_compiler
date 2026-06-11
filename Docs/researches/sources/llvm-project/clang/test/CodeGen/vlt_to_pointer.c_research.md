# Research: sources/llvm-project/clang/test/CodeGen/vlt_to_pointer.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/vlt_to_pointer.c`
Purpose: validates decay and pointer arithmetic for pointers to VLA types, including function parameters and function returns involving runtime bounds. Symbols global `c`, functions `f`, `test`, and `main` compare addresses through `int (**v)[*m * 2]`; risk is losing captured extents when forming or comparing pointers to VLA objects.
