# Research: sources/libabigail/tests/data/test-read-ctf/test-bitfield-enum.c

Source group: `group-004745-be6782a66018`
Grouped report: `Docs/researches/groups/group-004745-be6782a66018_research.md`

## `sources/libabigail/tests/data/test-read-ctf/test-bitfield-enum.c`
Purpose: enum-backed bitfield coverage. `struct input { enum event_kind kind : 16; }` with global `e` checks that the reader preserves both enum type and bit-width.
