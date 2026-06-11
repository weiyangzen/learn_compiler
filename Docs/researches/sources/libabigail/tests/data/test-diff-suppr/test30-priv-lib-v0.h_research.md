# Research: sources/libabigail/tests/data/test-diff-suppr/test30-priv-lib-v0.h

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-suppr/test30-priv-lib-v0.h`
Private header baseline defining `non_defined_class` with inline virtuals and one undefined virtual `virtual_func1()`, plus `virtual_func_to_be_removed()`. Comments explain it yields a declaration-only-like DWARF shape in some TUs. Risk: vtable and class completeness across libraries are the main study points.
