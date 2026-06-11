# Research: sources/llvm-project/clang/test/CodeGen/func-in-block.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/func-in-block.c`
Purpose: ensures `__func__` inside a block literal gets the synthesized block-invoke name, not the enclosing function’s name. Symbols are external `PRINTF`, `B`, `main`, and the generated constant `@__func__.__main_block_invoke` checked in IR. Dependencies are Apple blocks codegen and `__func__` string constant synthesis. Risk is incorrect debug/user-visible function-name materialization inside nested block bodies.
