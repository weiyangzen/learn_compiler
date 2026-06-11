# Research: sources/llvm-project/clang/test/Modules/merge-template-friend.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/merge-template-friend.cpp`
Purpose/role: checks friend templates declared/defined across separate modules merge cleanly. Important symbols/configuration: builds modules `a` and `b`, then includes `friend.h` and `def.h` and instantiates `::ns::C<int> c;`. Dependencies/integration: `%S/Inputs/merge-template-friend/module.modulemap`. Risks/study notes: friend template merging can fail only when multiple PCMs are loaded together, so the explicit split build matters.
