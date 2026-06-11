# Research: sources/libabigail/tests/data/test-read-ctf/test-callback.c

Source group: `group-004745-be6782a66018`
Grouped report: `Docs/researches/groups/group-004745-be6782a66018_research.md`

## `sources/libabigail/tests/data/test-read-ctf/test-callback.c`
Purpose: callback-member fixture. `struct test` contains `void (*fn1)(int,long)`, function `f2` matches it, and `assign` stores the pointer; risk is preserving member function-pointer types even though `tt` is uninitialized and runtime behavior is irrelevant.
