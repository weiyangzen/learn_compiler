# Research: sources/llvm-project/clang/test/Index/load-decls.c

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/load-decls.c`
Basic declaration-loading coverage for enums and function parameters. `enum Color` includes aliasing enumerator `Rouge = Red`, and `PR17970(void (*)(int), float)` tests nested anonymous parameter declarations. Integration role is simple AST cursor loading and reference emission for enumerator initializers.
