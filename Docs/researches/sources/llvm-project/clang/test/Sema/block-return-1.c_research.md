# Research: sources/llvm-project/clang/test/Sema/block-return-1.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/block-return-1.c`
Purpose: checks that a non-void-inferred block returning `1` on one path must return a value on all paths. Single function `foo` isolates the diagnostic. Integration role: minimal control-flow completeness test for block return inference.
