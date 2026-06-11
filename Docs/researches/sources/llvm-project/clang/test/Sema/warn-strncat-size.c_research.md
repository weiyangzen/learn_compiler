# Research: sources/llvm-project/clang/test/Sema/warn-strncat-size.c

Source group: `group-006060-b3a6baba302d`
Grouped report: `Docs/researches/groups/group-006060-b3a6baba302d_research.md`

## `sources/llvm-project/clang/test/Sema/warn-strncat-size.c`
Companion test for `-Wstrncat-size`, focusing on wrong-size and overflow-prone `n` arguments. It validates both builtins and library declarations, distinguishes “size of source” warnings from “too large for destination” warnings, and checks flexible-array / VLA handling. Study note: recommended fix-it text consistently points to “free space minus terminating null byte”.
