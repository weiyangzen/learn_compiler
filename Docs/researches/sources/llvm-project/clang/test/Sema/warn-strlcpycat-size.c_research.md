# Research: sources/llvm-project/clang/test/Sema/warn-strlcpycat-size.c

Source group: `group-006060-b3a6baba302d`
Grouped report: `Docs/researches/groups/group-006060-b3a6baba302d_research.md`

## `sources/llvm-project/clang/test/Sema/warn-strlcpycat-size.c`
Exercises `-Wstrlcpy-strlcat-size` heuristics for mistakenly passing source size instead of destination size. It covers globals, struct fields, pointer indirections, pointer-offset destinations, flexible arrays, size-1 arrays, and VLAs. Important integration detail is fix-it generation only when the destination size is knowable and sensible.
