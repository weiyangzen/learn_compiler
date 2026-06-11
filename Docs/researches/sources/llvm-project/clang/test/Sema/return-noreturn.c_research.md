# Research: sources/llvm-project/clang/test/Sema/return-noreturn.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/return-noreturn.c`
Tests `-Wmissing-noreturn` inference and contradictory `noreturn` definitions, including blocks and infinite loops. It distinguishes functions that could be marked `noreturn` from those incorrectly declared `noreturn` but able to return. Integration role is CFG-based termination analysis.
