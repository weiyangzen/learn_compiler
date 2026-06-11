# Research: sources/libabigail/tests/data/test-read-ctf/test-callback2.c

Source group: `group-004745-be6782a66018`
Grouped report: `Docs/researches/groups/group-004745-be6782a66018_research.md`

## `sources/libabigail/tests/data/test-read-ctf/test-callback2.c`
Purpose: self-referential callback type fixture. `struct s0` contains `int (*mem_fun)(struct s0 *)`, and global `s0` makes the type visible; study note is that the parameter references the enclosing incomplete type.
