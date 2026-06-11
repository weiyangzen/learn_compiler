# Research: sources/llvm-project/clang/test/Modules/no-undeclared-includes.c

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/no-undeclared-includes.c`
Purpose/role: positive test for `no_undeclared_includes` when the needed dependency is explicitly declared via `use`. Important symbols/configuration: `module cstd [no_undeclared_includes]` contains textual `assert.h` and `use base`; `assert.h` includes `base.h`; client includes `<assert.h>`. Dependencies/integration: generated temp-tree module map with `base` module. Risks/study notes: clarifies that no-undeclared mode is about undeclared dependencies, not about banning all nested includes.
