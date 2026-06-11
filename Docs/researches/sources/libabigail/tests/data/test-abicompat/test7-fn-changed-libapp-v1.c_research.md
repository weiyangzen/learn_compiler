# Research: sources/libabigail/tests/data/test-abicompat/test7-fn-changed-libapp-v1.c

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abicompat/test7-fn-changed-libapp-v1.c`
New provider changes `add` to return `int` and extends `struct Student` with `float percentage`, while `print` formats the larger by-value struct. Integration role is a compound ABI change fixture across return type and aggregate calling convention. Risk: this is incompatible on multiple axes simultaneously.
