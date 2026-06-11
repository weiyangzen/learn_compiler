# Research: sources/libabigail/tests/data/test-diff-suppr/test4-local-suppr-v0.c

Source group: `group-004744-a1788f320c42`
Grouped report: `Docs/researches/groups/group-004744-a1788f320c42_research.md`

## `sources/libabigail/tests/data/test-diff-suppr/test4-local-suppr-v0.c`
Baseline local-suppression source. It includes public header, privately defines `struct private_data { int private_data0; }`, and exports `foo(public_type*, a_not_private_type*)`. Integration role: suppression should ignore private-data changes but not public header changes.
