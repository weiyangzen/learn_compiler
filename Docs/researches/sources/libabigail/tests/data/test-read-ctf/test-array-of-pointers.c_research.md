# Research: sources/libabigail/tests/data/test-read-ctf/test-array-of-pointers.c

Source group: `group-004745-be6782a66018`
Grouped report: `Docs/researches/groups/group-004745-be6782a66018_research.md`

## `sources/libabigail/tests/data/test-read-ctf/test-array-of-pointers.c`
Purpose: nested pointer/array/member-type fixture. `css_set` and `cgroup` each contain arrays of `struct state*`, while `task` and `state` reference other forward-declared structs; study note is that this stresses recursive graph construction around arrays of pointers.
