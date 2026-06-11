# Research: sources/libabigail/tests/data/test-abidiff-exit/test-fam1-v1.c

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/test-fam1-v1.c`
Variant inserts `char member1` before the flexible array member. Integration role is to test whether additions before a true FAM can be specially handled. Risk: such changes may be source-allowed in kABI policies but are still real layout changes.
