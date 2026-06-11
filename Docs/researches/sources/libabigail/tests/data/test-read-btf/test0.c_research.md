# Research: sources/libabigail/tests/data/test-read-btf/test0.c

Source group: `group-004745-be6782a66018`
Grouped report: `Docs/researches/groups/group-004745-be6782a66018_research.md`

## `sources/libabigail/tests/data/test-read-btf/test0.c`
Purpose: BTF reader coverage for enums, union members, qualifiers, arrays, and globals. Key types are `ENUM_TYPE`, `ANOTHER_ENUM_TYPE`, `u_type`, and `foo_type`; `fn0(const foo_type*)` and global `foos[2]` make those types reachable through BTF-emitted debug info.
