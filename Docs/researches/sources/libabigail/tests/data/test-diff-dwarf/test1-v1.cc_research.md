# Research: sources/libabigail/tests/data/test-diff-dwarf/test1-v1.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-dwarf/test1-v1.cc`
Variant adding `unsigned m01` between `m0` and `m1`. Purpose is inserted-member detection and consequent size/offset drift. Risk: this is a classic ABI break despite unchanged consumer signature `foo(S&)`.
