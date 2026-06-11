# Research: sources/libabigail/tests/data/test-diff-dwarf/test30-vtable-changes-v1.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-dwarf/test30-vtable-changes-v1.cc`
Variant inserts `fvtable_breaker()` between `fn0` and `fn1`. Risk: more severe than append-only changes because downstream slot numbers move.
