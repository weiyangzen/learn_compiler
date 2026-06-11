# Research: sources/libabigail/tests/data/test-diff-dwarf/test18-alias-sym-v1.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-dwarf/test18-alias-sym-v1.cc`
Alias/versioning variant. It keeps `foo()`, attaches `foo_alias@VERSION_1.0` via `.symver`, declares `foo_another_alias` as a GCC alias of `_Z3foov`, and adds `bar()`. Study note: this is a symbol-graph test more than a type test.
