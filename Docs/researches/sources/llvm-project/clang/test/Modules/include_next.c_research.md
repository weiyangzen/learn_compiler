# Research: sources/llvm-project/clang/test/Modules/include_next.c

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/include_next.c`
Purpose/role: verifies `#include_next` behavior matches both with and without modules. Important symbols/configuration: include path order `x` then `y`, headers `a.h` and `subdir/b.h`, and `_Static_assert`s on `ax`, `ay`, `bx`, `by`. Dependencies/integration: same source is compiled once textually and once with implicit modules. Risks/study notes: catches regressions where moduleization changes multi-directory header layering.
