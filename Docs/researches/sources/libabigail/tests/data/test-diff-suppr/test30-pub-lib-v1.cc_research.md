# Research: sources/libabigail/tests/data/test-diff-suppr/test30-pub-lib-v1.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-suppr/test30-pub-lib-v1.cc`
Variant updates `private_function` to use `virtual_func_inserted()`, grows `S::priv_type` with `int member1`, and changes `public_function` accordingly. Risk: combines private vtable change with growth of a nested private implementation type.
