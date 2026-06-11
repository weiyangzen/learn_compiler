# Research: sources/libabigail/tests/data/test-read-ctf/test-conflicting-type-syms-a.c

Source group: `group-004745-be6782a66018`
Grouped report: `Docs/researches/groups/group-004745-be6782a66018_research.md`

## `sources/libabigail/tests/data/test-read-ctf/test-conflicting-type-syms-a.c`
Purpose: symbol/type-name conflict fixture. Typedefs `a_t` and `b_t` are both `long`, while variable `a` and variable `ignore2` create name/symbol patterns that can collide across TUs.
