# Research: sources/libabigail/tests/data/test-diff-dwarf/test14-inline-v0.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-dwarf/test14-inline-v0.cc`
Inlining-behavior baseline. `foo()` is out-of-line and comments require `-O0` so `bar()` calls a non-inlined function. Integration role: verify that optimization-induced inline differences do not mislead ABI comparison.
