# Research: sources/libabigail/tests/data/test-diff-dwarf/test24-added-fn-parms-v1.c

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-dwarf/test24-added-fn-parms-v1.c`
Defines `fun()` and then another `fun(unsigned,char,int)` in C. Study note: source is intentionally provocative because C has no overloading; the fixture likely targets compiler/debug behavior around duplicate names and added parameters rather than portable C semantics.
