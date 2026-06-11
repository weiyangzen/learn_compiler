# Research: sources/libabigail/tests/data/test-diff-suppr/test33-v0.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-suppr/test33-v0.cc`
Baseline for class-targeted suppression. It includes `test33-v0.h`, defines internal `to_suppress` with methods returning `int`/`char`, and public `to_keep` methods from the header; `foo(to_suppress&)` and `bar(to_keep&)` expose both. Integration role: suppress one class while retaining diffs on another.
