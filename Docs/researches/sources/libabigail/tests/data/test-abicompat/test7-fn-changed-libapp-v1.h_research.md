# Research: sources/libabigail/tests/data/test-abicompat/test7-fn-changed-libapp-v1.h

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abicompat/test7-fn-changed-libapp-v1.h`
Updated header matching the new provider: `int add(float,float)` and a larger `struct Student`. This makes the test usable for header-based and BTF-based consumers alike. Study note: by-value aggregate ABI changes are especially architecture-sensitive.
