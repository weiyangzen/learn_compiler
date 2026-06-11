# Research: sources/libabigail/tests/data/test-abidiff-exit/test-fam2-v1.c

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/test-fam2-v1.c`
Variant inserts `member1` before the fixed array. Integration role is to show that FAM-specific suppression must not apply to ordinary arrays. Risk: naive pattern matching on field names like `pad` would be wrong.
