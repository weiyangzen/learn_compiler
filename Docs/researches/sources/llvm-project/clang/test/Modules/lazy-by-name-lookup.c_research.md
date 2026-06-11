# Research: sources/llvm-project/clang/test/Modules/lazy-by-name-lookup.c

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/lazy-by-name-lookup.c`
Purpose/role: tests partial module-map discovery by name before later header-based loading. Important symbols/configuration: debug pragmas `module_lookup A`, `module_map A`, `module_map B`, then include `<B.h>`; expected warning says `B` is unknown until header search loads it. Dependencies/integration: top-level map with modules `A` and `B`. Risks/study notes: good micro-test for separation between “known in ModuleMap by name” and “loaded from map”.
