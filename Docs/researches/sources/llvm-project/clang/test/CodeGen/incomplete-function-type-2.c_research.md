# Research: sources/llvm-project/clang/test/CodeGen/incomplete-function-type-2.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/incomplete-function-type-2.c`
Purpose: regression for incomplete function return types used via typedefs and function pointers, ensuring codegen does not crash and emits a callable pointer parameter. Symbols are forward-declared `struct test10_B`, typedef `test10_F3`, functions `test10_foo`, `test10_b`, and `test10_bar`. Dependencies are function-type canonicalization before full record completion. Integration role is robustness around incomplete-type state in `CodeGenTypes`.
