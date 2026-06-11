# Research: sources/llvm-project/clang/test/CodeGen/enum3.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/enum3.c`
Purpose: checks C23 enums with `_Atomic(int)` underlying type strip atomic semantics during lowering. Symbol `enum E` and function `test` show values move as plain `i32`; risk is accidentally preserving atomic load/store behavior.
