# Research: sources/libabigail/tests/data/test-diff-suppr/test30-pub-lib-v0.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-suppr/test30-pub-lib-v0.cc`
Public library baseline. It includes public/private headers, defines `private_function(non_defined_class*)`, defines `S::priv_type` holding `non_defined_class*`, and exposes `public_function(S*)`. Integration role: public API depends on private class only through nested private storage.
