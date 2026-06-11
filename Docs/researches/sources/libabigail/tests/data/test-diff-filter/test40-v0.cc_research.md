# Research: sources/libabigail/tests/data/test-diff-filter/test40-v0.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-filter/test40-v0.cc`
Baseline cv-qualification-on-parameter test. `foo(const S, int, const bool)` takes small value type `S { int m; }`, and `bar()` calls it. Integration role: compare removal of top-level `const` on a scalar parameter.
