# Research: sources/libabigail/tests/data/test-diff-dwarf/test12-v0.c

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-dwarf/test12-v0.c`
Symbol-versioning baseline shared object. `_foo1` and `_foo2` are real implementations, with `.symver` attaching `foo@VERSION_1.0` and default `foo@@VERSION_2.0`; linker version script is required by comments. Integration role: compare symbol-version sets, not C types.
