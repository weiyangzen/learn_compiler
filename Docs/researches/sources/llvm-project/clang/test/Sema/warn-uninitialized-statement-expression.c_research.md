# Research: sources/llvm-project/clang/test/Sema/warn-uninitialized-statement-expression.c

Source group: `group-006060-b3a6baba302d`
Grouped report: `Docs/researches/groups/group-006060-b3a6baba302d_research.md`

## `sources/llvm-project/clang/test/Sema/warn-uninitialized-statement-expression.c`
Tests `-Wuninitialized` inside GNU statement expressions and comma expressions used during self-initialization. It covers scalars, structs, nested statement expressions, and pointer self-use. Study note: the file also records a known missed warning for member access from an uninitialized aggregate.
