# Research: sources/llvm-project/clang/test/Sema/block-return-2.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/block-return-2.c`
Purpose: validates `noreturn` on a block literal. The block in `foo` is marked `noreturn` but falls through, triggering the expected error. Integration role: small attribute/CFG consistency test for blocks.
