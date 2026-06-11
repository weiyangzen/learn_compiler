# Research: sources/llvm-project/clang/test/Modules/new-delete.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/new-delete.cpp`
Purpose/role: ensures module imports do not suppress ordinary new/delete diagnostics. Important symbols/configuration: module `M` defines `A` whose destructor wrongly does `delete p` after `new int[32]`, and `B` with declaration only; after import, TU defines `B::B() : p(new int[32]) {}`. Dependencies/integration: self-contained synthetic module, run in default and `-std=c++26`. Risks/study notes: warning attribution must survive module boundaries.
