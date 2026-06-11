# Research: sources/llvm-project/clang/test/Sema/warn-unused-but-set-parameters.c

Source group: `group-006060-b3a6baba302d`
Grouped report: `Docs/researches/groups/group-006060-b3a6baba302d_research.md`

## `sources/llvm-project/clang/test/Sema/warn-unused-but-set-parameters.c`
Checks `-Wunused-but-set-parameter` on ordinary functions, blocks, structs passed by value, and increment/decrement forms. `__attribute__((unused))` suppresses the warning as expected. Integration role is parameter write-only-use tracking.
