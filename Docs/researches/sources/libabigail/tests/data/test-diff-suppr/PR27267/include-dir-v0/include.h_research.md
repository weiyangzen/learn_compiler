# Research: sources/libabigail/tests/data/test-diff-suppr/PR27267/include-dir-v0/include.h

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-suppr/PR27267/include-dir-v0/include.h`
Public header for suppression regression PR27267. It forward-declares `opaque_enum` and `opaque_struct`, typedefs them, and declares `fn(opaque_struct*, opaque_enum*)`. Integration role: keep public API opaque so internal definition changes can be selectively suppressed.
