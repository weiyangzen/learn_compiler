# Research: sources/libabigail/tests/data/test-lookup-syms/test1.c

Source group: `group-004745-be6782a66018`
Grouped report: `Docs/researches/groups/group-004745-be6782a66018_research.md`

## `sources/libabigail/tests/data/test-lookup-syms/test1.c`
Purpose: ELF symbol-version lookup fixture. Internal functions `_foo1` and `_foo2` are mapped to public `foo@VERSION_1.0` and default `foo@@VERSION_2.0`; risk under test is distinguishing versioned aliases from implementation names.
