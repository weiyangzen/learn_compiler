# Research: sources/llvm-project/clang/test/Sema/warn-unused-label.c

Source group: `group-006060-b3a6baba302d`
Grouped report: `Docs/researches/groups/group-006060-b3a6baba302d_research.md`

## `sources/llvm-project/clang/test/Sema/warn-unused-label.c`
Simple label-usage regression. It distinguishes a genuinely unused label, an explicitly `unused`-annotated label, and misuse of `noreturn` on a label. This test is mostly about attribute acceptance and basic control-flow reference tracking.
