# Research: sources/libabigail/tests/data/test-read-ctf/test6.c

Source group: `group-004745-be6782a66018`
Grouped report: `Docs/researches/groups/group-004745-be6782a66018_research.md`

## `sources/libabigail/tests/data/test-read-ctf/test6.c`
Purpose: composite-struct fixture with typedefs and callback member. `struct s0` contains embedded structs `b0`/`b1`, typedef-backed fields `integer`/`byte`, and member `mem_fun f`; `fun` stores itself into `f`, so the file ties together self-referential function pointers and nested record layout.
