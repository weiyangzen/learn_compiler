# Research: sources/libabigail/tests/data/test-diff-dwarf/test28-vtable-changes-v1.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-dwarf/test28-vtable-changes-v1.cc`
Variant makes `bar()` virtual and adds virtual destructor `~S()`. Risk: this reorders/extends the vtable and changes object ABI even though method bodies remain trivial.
