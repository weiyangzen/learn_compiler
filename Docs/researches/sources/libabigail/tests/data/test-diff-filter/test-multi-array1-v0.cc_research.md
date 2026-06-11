# Research: sources/libabigail/tests/data/test-diff-filter/test-multi-array1-v0.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-filter/test-multi-array1-v0.cc`
Multi-array baseline with global `int tab[4][3] = {};` and `foo()` reading `tab[3][2]`. Purpose is array-shape diffing on globals, not structs. Risk: access expression intentionally becomes out-of-range in the variant.
