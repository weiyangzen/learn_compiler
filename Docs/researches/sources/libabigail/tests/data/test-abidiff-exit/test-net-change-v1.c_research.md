# Research: sources/libabigail/tests/data/test-abidiff-exit/test-net-change-v1.c

Source group: `group-004743-f44c3d40f8ee`
Grouped report: `Docs/researches/groups/group-004743-f44c3d40f8ee_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/test-net-change-v1.c`
Purpose: counterpart to the net-change baseline, adding `var_added`, `fun_added`, and `struct type_added`, while widening the previously existing `var_changed`, `fun_changed`, and `struct type_changed::x` from `int` to `long`. `victim` remains as the reachability anchor for `type_changed`. Integration role is to test whether abidiff’s exit or summary logic distinguishes net additions/removals from genuine type/signature changes. Risk/study note: additions and removals can numerically cancel, so the changed shared symbols are the critical signal.
