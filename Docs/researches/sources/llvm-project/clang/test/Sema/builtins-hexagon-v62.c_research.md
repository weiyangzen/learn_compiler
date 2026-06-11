# Research: sources/llvm-project/clang/test/Sema/builtins-hexagon-v62.c

Source group: `group-006051-906907c1e9a5`
Grouped report: `Docs/researches/groups/group-006051-906907c1e9a5_research.md`

## `sources/llvm-project/clang/test/Sema/builtins-hexagon-v62.c`
Purpose: feature matrix for Hexagon v62 where both v60 and v62 builtins succeed but v65 remains gated. Configuration is identical aside from `-target-cpu hexagonv62`. Study note: these tiny files are valuable because each isolates one feature boundary, which keeps failures easy to localize.
