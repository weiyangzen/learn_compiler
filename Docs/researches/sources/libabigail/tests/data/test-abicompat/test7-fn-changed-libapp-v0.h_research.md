# Research: sources/libabigail/tests/data/test-abicompat/test7-fn-changed-libapp-v0.h

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abicompat/test7-fn-changed-libapp-v0.h`
Old public header defining `struct Student { int usn; char *name; }`, `float add`, and `void print(const struct Student)`. It is the consumer contract for both normal and BTF-annotated builds. Risk: both function signature and struct layout are altered in v1.
