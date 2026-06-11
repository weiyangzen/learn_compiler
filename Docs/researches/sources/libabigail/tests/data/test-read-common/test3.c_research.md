# Research: sources/libabigail/tests/data/test-read-common/test3.c

Source group: `group-004745-be6782a66018`
Grouped report: `Docs/researches/groups/group-004745-be6782a66018_research.md`

## `sources/libabigail/tests/data/test-read-common/test3.c`
Purpose: alias-heavy shared-object fixture. `foo`, `foo__`, and `__foo__` are aliases of `__foo`; integration role is testing multiple alias records while avoiding `_init`/`_fini` noise via the documented `crti.o` linkage.
