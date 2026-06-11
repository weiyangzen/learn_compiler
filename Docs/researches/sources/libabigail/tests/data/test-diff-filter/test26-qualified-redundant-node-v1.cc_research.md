# Research: sources/libabigail/tests/data/test-diff-filter/test26-qualified-redundant-node-v1.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-filter/test26-qualified-redundant-node-v1.cc`
Variant adds `char m1` to `FooStruct::Embedded`. Risk: the underlying leaf changes once but is reachable through multiple qualified/typedef layers.
