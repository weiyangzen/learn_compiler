# Research: sources/llvm-project/clang/test/Modules/include-relative.c

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/include-relative.c`
Purpose/role: checks relative includes inside modularized headers continue to resolve under modules. Important symbols/configuration: `#include "a.h"` and `int f(void) { return n; }`, with `expected-no-diagnostics`. Dependencies/integration: copies `%S/Inputs/include-relative` into a temp include root and builds with implicit module maps. Risks/study notes: simple but useful for header-location normalization issues.
