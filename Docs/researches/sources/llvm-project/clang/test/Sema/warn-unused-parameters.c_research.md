# Research: sources/llvm-project/clang/test/Sema/warn-unused-parameters.c

Source group: `group-006060-b3a6baba302d`
Grouped report: `Docs/researches/groups/group-006060-b3a6baba302d_research.md`

## `sources/llvm-project/clang/test/Sema/warn-unused-parameters.c`
Checks plain `-Wunused-parameter` behavior and ensures only the unsuppressed `y` parameters warn in a function and a block. Additional runs under `-Wunused`, `-Weverything`, and `-Wno-unused` verify diagnostic counts. Integration role is warning-group composition rather than semantic corner cases.
