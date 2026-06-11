# Research: sources/llvm-project/clang/test/Modules/local-submodule-visibility-transitive-import.c

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/local-submodule-visibility-transitive-import.c`
Purpose/role: regression test for transitive macro visibility with local submodule visibility enabled. Important symbols/configuration: module `Other` with `O1`/`O2`/`O3`, umbrella `Top`, macros `MACRO_A`, `MACRO_B`, `MACRO_D`, and explicit `export Other.O3`. Dependencies/integration: `Top/Top.h` reaches `D.h` through `C.h`, so `OTHER_MACRO3` must stay visible transitively. Risks/study notes: macro reachability under LSV is easy to over-prune.
