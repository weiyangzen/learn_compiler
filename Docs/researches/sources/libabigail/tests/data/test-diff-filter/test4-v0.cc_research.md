# Research: sources/libabigail/tests/data/test-diff-filter/test4-v0.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-filter/test4-v0.cc`
Baseline access-suppression fixture. `C0` has private constructor helper `foo(const C0&)`, free `foo(const C0&)`, and `C1::bar(C0&)`; integration role is compare accessibility changes on a class whose public exposure is limited through references. Study note: `C0`’s constructor itself is private here.
