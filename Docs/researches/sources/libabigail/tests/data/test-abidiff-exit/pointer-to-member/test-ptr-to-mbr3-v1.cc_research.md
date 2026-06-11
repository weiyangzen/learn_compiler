# Research: sources/libabigail/tests/data/test-abidiff-exit/pointer-to-member/test-ptr-to-mbr3-v1.cc

Source group: `group-004742-060f9468fbe7`
Grouped report: `Docs/researches/groups/group-004742-060f9468fbe7_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/pointer-to-member/test-ptr-to-mbr3-v1.cc`
New deduced pointer-to-member becomes `signed char U::*` by switching both owner and member type. Integration role is a stronger inferred-type regression case. Risk: tooling must compare deduced canonical types, not source spelling.
