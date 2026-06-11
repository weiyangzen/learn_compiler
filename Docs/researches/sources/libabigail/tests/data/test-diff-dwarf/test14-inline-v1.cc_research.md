# Research: sources/libabigail/tests/data/test-diff-dwarf/test14-inline-v1.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-dwarf/test14-inline-v1.cc`
Optimized counterpart to the previous file. Same source-level API, but comments require `-O2` so `foo()` is likely inlined into `bar()`. Study note: semantic sameness with different DWARF/codegen is the point.
