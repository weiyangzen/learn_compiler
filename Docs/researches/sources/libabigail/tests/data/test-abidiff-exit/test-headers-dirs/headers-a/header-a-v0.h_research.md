# Research: sources/libabigail/tests/data/test-abidiff-exit/test-headers-dirs/headers-a/header-a-v0.h

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/test-headers-dirs/headers-a/header-a-v0.h`
Public header A declaring opaque/public typedef chains and function-pointer typedefs, then APIs `foo` and `bar`. It depends on types from header B (`second_public_struct_pointer_type`, `second_opaque_struct_pointer_type`) already being visible, so include order is significant. Study note: that cross-header dependency is intentional because the test exercises redundant diff paths through typedefs and function params.
