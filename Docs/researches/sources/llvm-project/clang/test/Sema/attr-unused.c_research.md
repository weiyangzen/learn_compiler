# Research: sources/llvm-project/clang/test/Sema/attr-unused.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/attr-unused.c`
Purpose: tests `unused` semantics together with `-Wunused` and `-Wused-but-marked-unused`. Important symbols cover unused variables/types/structs (`Int_unused`, `Test0_unused`) and parameters (`f3`-`f6`), including “marked unused but was used” warnings. Integration role: couples attribute handling with later diagnostic passes; study note: this file is about warning suppression correctness, not attribute parsing alone.
