# Research: sources/libabigail/tests/data/test-abidiff-exit/PR30048-test-v0.c

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/PR30048-test-v0.c`
Baseline C fixture with `struct S` holding function pointers whose parameter types differ only by qualifier placement on `int*`. It targets subtle qualifier handling in function pointer types. Risk: `restrict`/`const` on pointed-to vs pointer object are easy to mis-normalize.
