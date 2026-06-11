# Research: sources/libabigail/tests/data/test-read-common/crti.c

Source group: `group-004745-be6782a66018`
Grouped report: `Docs/researches/groups/group-004745-be6782a66018_research.md`

## `sources/libabigail/tests/data/test-read-common/crti.c`
Purpose: dummy CRT object exposing `_init` and `_fini` with default visibility. Integration role is explicitly documented: link tests against this object to avoid false positives when system `crti.o` symbol exposure differs across toolchains.
