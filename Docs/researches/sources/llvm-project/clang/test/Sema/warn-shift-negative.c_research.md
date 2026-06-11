# Research: sources/llvm-project/clang/test/Sema/warn-shift-negative.c

Source group: `group-006060-b3a6baba302d`
Grouped report: `Docs/researches/groups/group-006060-b3a6baba302d_research.md`

## `sources/llvm-project/clang/test/Sema/warn-shift-negative.c`
Single-case regression for `-Wshift-count-negative`: shifting by a constant `-1`. Purpose is simple constant-evaluation warning coverage. No broader control-flow or fix-it behavior is involved.
