# Research: sources/llvm-project/clang/test/CodeGen/attr-malloc.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-malloc.c`
Purpose: distinguishes plain `malloc` from deallocator-annotated `malloc(...)` forms in IR. `MallocFunc` should get `noalias`, while `MallocFunc2` and `MallocFunc3` intentionally should not. Integration role is guarding semantics around allocation contracts and alias analysis; risk is a future policy change on whether deallocator-annotated forms also imply `noalias`.
