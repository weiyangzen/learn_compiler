# Research: sources/libabigail/tests/data/test-abidiff-exit/test-net-change-v0.c

Source group: `group-004743-f44c3d40f8ee`
Grouped report: `Docs/researches/groups/group-004743-f44c3d40f8ee_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/test-net-change-v0.c`
Purpose: baseline for net-change accounting across removed symbols, changed symbols, and changed types. Important symbols are `var_removed`, `fun_removed`, `var_changed`, `fun_changed`, `struct type_removed`, `struct type_changed`, and `victim(struct type_changed*)`, where `victim` forces `type_changed` to be used. Dependencies are plain C object/function/type emission rules. Study note: this file is designed so a later version can offset removals with additions while still preserving a true type change on `type_changed`.
