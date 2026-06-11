# Research: sources/libabigail/tests/data/test-abidiff-exit/test-member-size-v0.cc

Source group: `group-004743-f44c3d40f8ee`
Grouped report: `Docs/researches/groups/group-004743-f44c3d40f8ee_research.md`

## `sources/libabigail/tests/data/test-abidiff-exit/test-member-size-v0.cc`
Purpose: baseline layout fixture for member-size propagation through direct members, pointers, nested aggregates, and an anonymous struct inside `U`. Key types are forward-declared `M`, then mutually referential `S`/`M`, plus wrappers `T` and `U`; exported anchors `reg1(S*, T*, T*)` and `reg2(U*)` keep those types reachable in debug/ABI data. Dependencies are only language-level layout rules and pointer/reference relationships. Study note: `S` is embedded by value inside both `T` and `U`, so any later `S` size change should cascade into those enclosing types.
