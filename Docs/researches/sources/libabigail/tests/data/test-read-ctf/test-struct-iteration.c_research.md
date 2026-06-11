# Research: sources/libabigail/tests/data/test-read-ctf/test-struct-iteration.c

Source group: `group-004745-be6782a66018`
Grouped report: `Docs/researches/groups/group-004745-be6782a66018_research.md`

## `sources/libabigail/tests/data/test-read-ctf/test-struct-iteration.c`
Purpose: rich struct-iteration fixture with named/unnamed subobjects. `struct foo_t` combines scalar fields, self-pointer, named union `named`, nested anonymous struct/union, empty struct/union declarations, and trailing field `after_the_end`; risk is iteration order and omission of intentionally empty members.
