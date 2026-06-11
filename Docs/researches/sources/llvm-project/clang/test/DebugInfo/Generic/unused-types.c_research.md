# Research: sources/llvm-project/clang/test/DebugInfo/Generic/unused-types.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/unused-types.c`
Purpose: verifies `-debug-info-kind=unused-types` retains otherwise unused typedef/struct/enum/union metadata at TU and local scope, while normal limited mode does not. Important symbols are `my_int`, `foo`, `bar`, `baz`, local `y/z/w`, and negative declarations `unused_*`. Integration is retained-types population and declaration pruning; risk is over-retention or leaks in limited mode.
