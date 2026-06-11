# Research: sources/llvm-project/clang/test/Modules/module_map_cwd.c

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/module_map_cwd.c`
Purpose/role: ensures `-fmodule-map-file=map` works when the map path is relative to the current working directory. Important symbols/configuration: generated `map` and `x.h`, `cd %t`, include `"x.h"`, and take address of `n`. Dependencies/integration: local cwd plus `-I.`. Risks/study notes: small path-resolution contract check.
