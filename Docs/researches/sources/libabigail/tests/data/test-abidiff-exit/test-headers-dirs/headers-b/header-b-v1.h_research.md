# Research: sources/libabigail/tests/data/test-abidiff-exit/test-headers-dirs/headers-b/header-b-v1.h

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/test-headers-dirs/headers-b/header-b-v1.h`
Header B v1 grows `second_public_struct` with `char m2`. Integration role is to induce a change that propagates indirectly through header A’s typedefs and function declarations. Risk: tools need to avoid duplicate/redundant reporting along those indirect paths.
