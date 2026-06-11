# Research: sources/libabigail/tests/data/test-read-ctf/test-anonymous-fields.c

Source group: `group-004745-be6782a66018`
Grouped report: `Docs/researches/groups/group-004745-be6782a66018_research.md`

## `sources/libabigail/tests/data/test-read-ctf/test-anonymous-fields.c`
Purpose: anonymous struct/union field fixture. `struct uprobe_task` exposes `vaddr` and `dup_xol_work` through unnamed subobjects, and global `t` makes the type reachable; risk under test is flattening anonymous fields correctly.
