# Research: sources/llvm-project/clang/test/Driver/systemz-march.c

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/systemz-march.c`
Purpose: exercises accepted and rejected SystemZ `-march=` values from `z10` through `z17`/`arch15`, with `z9` explicitly rejected. Important output is `-target-cpu` mapping, guarding CPU-name parsing and alias support. Risk: backend CPU list evolution will require maintenance.
