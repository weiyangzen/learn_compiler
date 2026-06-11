# Research: sources/libabigail/tests/data/test-abidiff-exit/test-headers-dirs/headers-b/header-b-v0.h

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/test-headers-dirs/headers-b/header-b-v0.h`
Header B v0 defines `second_opaque_struct_pointer_type`, `second_public_struct_pointer_type`, and `struct second_public_struct { int m1; }`. It provides the missing typedefs required by header A. Study note: this is the actual source of one of `bar`’s parameter-type layouts.
