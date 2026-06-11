# Research: sources/libabigail/tests/data/test-diff-dwarf/test13-v1.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-dwarf/test13-v1.cc`
Variant changes member types from `int` to `unsigned` and from `unsigned` to `long long`. Risk/study note: same member names but widened/signedness-changed basic types should surface as hard ABI differences.
