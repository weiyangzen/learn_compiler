# Research: sources/libabigail/tests/data/test-diff-suppr/test0-type-suppr-v0.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-suppr/test0-type-suppr-v0.cc`
Baseline PIMPL-style suppression test. `MyType` contains forward-declared nested `Private* priv`, and `Private` is defined with `int m0`; `foo(MyType*)` is public. Integration role: suppress changes to nested private implementation type.
