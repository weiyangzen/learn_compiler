# Research: sources/llvm-project/clang/test/Modules/lazy-by-header-private.c

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/lazy-by-header-private.c`
Purpose/role: checks lazy loading includes private module maps in header-to-module lookup. Important symbols/configuration: public `module.modulemap`, private `module.private.modulemap`, and TU include of `<A_Private.h>`. Dependencies/integration: expects two parses in lazy mode and direct loads in eager mode. Risks/study notes: private modules are easy to miss if only public maps are indexed.
