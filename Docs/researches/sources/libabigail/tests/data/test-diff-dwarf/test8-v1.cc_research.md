# Research: sources/libabigail/tests/data/test-diff-dwarf/test8-v1.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-dwarf/test8-v1.cc`
Variant changes `B0` to class form, adds second base `B1` with `unsigned m0`, and changes `S` to inherit both with `char m0`. Risk: base layout, object size, and potentially vptr/base offsets all change.
