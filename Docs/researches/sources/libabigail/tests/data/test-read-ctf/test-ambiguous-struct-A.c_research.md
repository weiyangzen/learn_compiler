# Research: sources/libabigail/tests/data/test-read-ctf/test-ambiguous-struct-A.c

Source group: `group-004745-be6782a66018`
Grouped report: `Docs/researches/groups/group-004745-be6782a66018_research.md`

## `sources/libabigail/tests/data/test-read-ctf/test-ambiguous-struct-A.c`
Purpose: CTF fixture for recursive/forward-declared type resolution. `struct A` is forward-declared, referenced from `struct B`, then defined with two embedded `struct B` members; the extra typedef `a_array[50]` and used globals force the reader to materialize the type in multiple contexts.
