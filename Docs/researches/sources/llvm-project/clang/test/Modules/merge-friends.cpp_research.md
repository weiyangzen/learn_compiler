# Research: sources/llvm-project/clang/test/Modules/merge-friends.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/merge-friends.cpp`
Purpose/role: checks merged friend declarations remain usable after import. Important symbols/configuration: includes `friend.h` and uses `N::foo *use;`. Dependencies/integration: `%S/Inputs/merge-friends`. Risks/study notes: simple front-end signal for more complicated friend-lookup merging underneath.
