# Research: sources/llvm-project/clang/test/Modules/merge-anon-in-template.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/merge-anon-in-template.cpp`
Purpose/role: regression test for merging anonymous entities inside templates across modular headers. Important symbols/configuration: includes `a.h` and `c.h`, then uses `is_floating<int>::type t;`. Dependencies/integration: `%S/Inputs/merge-anon-in-template` under implicit modules. Risks/study notes: the surface is tiny; the point is that imported template pieces must resolve to one coherent type.
