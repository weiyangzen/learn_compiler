# Research: sources/libabigail/tests/data/test-diff-dwarf/test28-vtable-changes-v0.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-dwarf/test28-vtable-changes-v0.cc`
Vtable baseline where `S` has one non-virtual `bar()` and virtual `baz()`/`foo()`. Only `S::bar()` is defined; free functions `baz` and `foo` are unrelated. Study note: the absence of definitions for the virtuals keeps focus on vtable shape from declarations.
