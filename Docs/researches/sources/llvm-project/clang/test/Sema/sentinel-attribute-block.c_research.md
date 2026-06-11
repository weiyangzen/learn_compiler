# Research: sources/llvm-project/clang/test/Sema/sentinel-attribute-block.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/sentinel-attribute-block.c`
Crash/regression test that applying `__sentinel__` to a block variable emits a warning rather than crashing. Very small, but it protects attribute handling on block types.
