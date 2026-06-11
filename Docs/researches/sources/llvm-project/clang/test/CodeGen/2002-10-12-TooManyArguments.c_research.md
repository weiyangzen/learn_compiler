# Research: sources/llvm-project/clang/test/CodeGen/2002-10-12-TooManyArguments.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2002-10-12-TooManyArguments.c`
Purpose: erroneous-source regression that should still compile to LLVM without crashing. Key code is calling `foo(1, 2, 3);` though `foo()` is declared without params; study note is old C permissiveness edge.
