# Research: sources/llvm-project/clang/test/Modules/lazy-by-header-umbrella-dir.c

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/lazy-by-header-umbrella-dir.c`
Purpose/role: verifies umbrella-directory membership triggers loading only the owning module. Important symbols/configuration: `module A { umbrella "subdir" }`, unrelated `Other` umbrella and `B` header module, plus a second `dotumbrella` map using `umbrella "."`; TU includes `subdir/foo.h`, `subdir/bar.h`, `C.h`, and `dotumbrella/dot.h`. Dependencies/integration: relies on lazy header indexing against umbrella directories. Risks/study notes: distinguishes header coverage from mere same-directory presence.
