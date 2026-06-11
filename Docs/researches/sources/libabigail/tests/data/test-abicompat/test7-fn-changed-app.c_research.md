# Research: sources/libabigail/tests/data/test-abicompat/test7-fn-changed-app.c

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abicompat/test7-fn-changed-app.c`
C consumer using `add(float,float)` and `print(struct Student)` from the v0 header, with optional BTF build instructions. Integration role is to feed both DWARF and BTF-based compatibility tests. Risk: `print` passes `struct Student` by value, so struct-size changes matter directly.
