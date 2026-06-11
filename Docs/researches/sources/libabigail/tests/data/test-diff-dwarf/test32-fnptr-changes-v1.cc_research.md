# Research: sources/libabigail/tests/data/test-diff-dwarf/test32-fnptr-changes-v1.cc

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-dwarf/test32-fnptr-changes-v1.cc`
Variant changes `fnptr0` parameter type, replaces `fnptr1`/`fnptr2` with `void*` and `int`, switches `callback` return to `void`, and changes `fn1` return. Risk: exercises distinctions between function pointers and non-function scalars/pointers.
