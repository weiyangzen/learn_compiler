# Research: sources/libabigail/tests/data/test-diff-dwarf/test33-fnref-changes-v1.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-dwarf/test33-fnref-changes-v1.cc`
Variant changes one function-ref signature and replaces others with references to pointer/scalar types; `callback` now returns `void`, and `fn1` return type changes too. Risk: these are strong ABI changes in low-level type nodes that can be easy to mis-render.
