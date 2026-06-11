# Research: sources/libabigail/tests/data/test-diff-filter/test1-v1.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-filter/test1-v1.cc`
Variant turns `C0` into class form and adds `char m0` before `int m1` in `C1`. Risk: `C0` may be semantically unchanged while `C1` is not; filtering should separate those.
