# Research: sources/llvm-project/clang/test/Modules/lazy-by-header-extern.c

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/lazy-by-header-extern.c`
Purpose/role: tests lazy module-map loading when headers are declared in `extern module` maps. Important symbols/configuration: top-level `module.modulemap` contains `extern module Ext`, `ExtUmbrellaHeader`, and `ExtUmbrellaDir`; `tu.c` includes headers from those external maps and checks `-Rmodule-map` remarks. Dependencies/integration: exercises regular headers, umbrella headers, and umbrella directories from external module maps. Risks/study notes: header cache population must follow extern declarations; otherwise includes succeed only in eager mode.
