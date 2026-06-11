# Research: sources/libabigail/tests/data/test-diff-dwarf/test36-ppc64-aliases-v0.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-dwarf/test36-ppc64-aliases-v0.cc`
PPC64-specific baseline. `struct S` has constructors, destructor, and `int m0`; comments require `-O2 -shared` on ppc64, where constructor/destructor aliases are ABI-relevant. Study note: platform specificity matters because PPC64 emits notable function aliases.
