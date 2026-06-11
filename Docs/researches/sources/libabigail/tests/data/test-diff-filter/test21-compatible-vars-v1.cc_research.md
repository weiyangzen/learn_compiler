# Research: sources/libabigail/tests/data/test-diff-filter/test21-compatible-vars-v1.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-filter/test21-compatible-vars-v1.cc`
Variant introduces `typedef_of_S` and uses it in `var0` with otherwise identical qualifiers. Intended as ABI-equivalent; filtering should suppress typedef-spelling noise.
