# Research: sources/llvm-project/clang/test/Modules/implicit-module-header-maps.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/implicit-module-header-maps.cpp`
Purpose/role: checks that implicit modules work through header maps, including remapped logical-to-physical header names. Important symbols/configuration: `%hmaptool`, `Before/Mapping.h`, `After/Mapping.h`, `FOO`, and module `a` containing `After/Mapping.h`. Dependencies/integration: the include succeeds only if both modules and header-map lookup are honored, because direct textual inclusion would trigger `#error foo`. Risks/study notes: good coverage for non-filesystem include resolution in module builds.
