# Research: sources/llvm-project/clang/test/CodeGen/staticinit.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/staticinit.c`
Purpose: broad static-initializer regression suite. It covers local statics for scalars, arrays, string pointers, structs, a pointer-to-local-static array (`g`), null-based pointer arithmetic in a struct initializer (`foo`), function address cast to integer (`f1`), and a switch-scoped static buffer (`f2`). Risk areas are constant expression evaluation, local-static naming, and pointer constant lowering.
