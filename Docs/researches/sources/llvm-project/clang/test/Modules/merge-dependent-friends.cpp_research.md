# Research: sources/llvm-project/clang/test/Modules/merge-dependent-friends.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/merge-dependent-friends.cpp`
Purpose/role: regression test for merging dependent friend declarations imported from modular headers. Important symbols/configuration: only includes `d.h` and expects no diagnostics. Dependencies/integration: `%S/Inputs/merge-dependent-friends` contains the actual friend pattern. Risks/study notes: the important guarantee is successful merge through template-dependent contexts.
