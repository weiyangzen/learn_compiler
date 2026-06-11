# Research: sources/libabigail/tests/data/test-diff-filter/test1-v0.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-filter/test1-v0.cc`
Baseline comparing struct/class access noise. `C0` is a struct with `m0`, `C1` is a class with private `m1`; `foo(C0&)` and `bar(C1*)` expose both. Integration role: contrast harmless access spelling with real layout change in `C1`.
