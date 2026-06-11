# Research: sources/libabigail/tests/data/test-abidiff/test-PR27985-v1.c

Source group: `group-004743-f44c3d40f8ee`
Grouped report: `Docs/researches/groups/group-004743-f44c3d40f8ee_research.md`

## `sources/libabigail/tests/data/test-abidiff/test-PR27985-v1.c`
Purpose: changed version of the pointer-leaf fixture, enlarging `leaf.numbers` from length 2 to 3. `struct node` and `foo(struct node*)` remain unchanged, preserving the indirection pattern. Integration role is to test whether abidiff reports the nested pointee-type change without falsely attributing a layout change to `node`. Risk/study note: this isolates array-bound changes as ABI-significant even when only reachable through a pointer.
