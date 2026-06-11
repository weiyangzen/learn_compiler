# Research: sources/llvm-project/clang/test/Modules/modulemaps-nomodules.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/modulemaps-nomodules.cpp`
Purpose/role: verifies module-map-associated includes behave like textual includes when modules are disabled, while still enforcing layering rules. Important symbols/configuration: include `"header.h"` expects private-header error, and AST dump must not contain `ImportDecl`. Dependencies/integration: `%S/Inputs/modulemaps-nomodules/module.modulemap`. Risks/study notes: important separation between module maps as layering metadata and actual module import behavior.
